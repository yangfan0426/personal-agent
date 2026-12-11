# 插件注册表与 MCP 设计

> 状态：设计稿 · 负责人：Plugin 组 · 关联需求：PLGM-001、PLGM-002、PLGM-003、PLGM-004、PLGM-005、PLGM-006
> 上级：[总体设计](../01-总体设计.md) · Host：[01-Host插件设计](01-Host插件设计.md) · MCP：[01-Agent/07-扩展与MCP](../01-Agent/07-扩展与MCP设计.md)

## 1. 背景、目标与非目标

### 1.1 背景与问题

插件来源多样：内置、自研、第三方、MCP server。如果任意来源都能安装：

- 恶意插件可执行任意代码；
- 版本混乱无法回滚；
- MCP 工具绕过权限。

**不做的后果**：供应链投毒、半安装状态、越权工具。

### 1.2 目标与非目标

目标：

- 注册表统一存 manifest/版本/来源/签名；
- 安装前校验来源/签名，失败不留半安装；
- 支持 semver 回滚；
- MCP server 登记/校验/权限映射。

非目标：

- 不实现插件运行时（见 01/02）；
- 不实现 MCP 协议（见 01-Agent/07）；
- 不做公开插件市场（v1）。

### 1.3 约束与假设

- 未校验来源默认拒绝；
- 远程 MCP 必须 HTTPS；
- 安装原子：校验→落盘→启用，失败回滚；
- 版本不可变，回滚只切指针；
- 安装/回滚写审计。

## 2. 上下文与边界

| 外部系统/角色 | 关系 | 接口/协议 | 信任边界 |
|---|---|---|---|
| 管理员 | 安装/回滚 | HTTPS | 管理员 |
| 插件包 | manifest/签名 | 包/HTTPS | 外部，需校验 |
| MCP Registry | 发现 server | HTTPS | 外部 |
| host/壳 | 加载插件 | 内部 | 受信 |

- 系统边界：本文负责“注册、安装、版本、来源”；不负责插件运行；
- 数据边界：注册表/版本在 PG，包在对象存储；
- 信任边界：外部包不可信，必须签名/来源校验。

## 3. 方案决策

| 方案 | 核心思路 | 代价/风险 | 结论 |
|---|---|---|---|
| A 任意来源安装 | 简单 | 风险高 | 不采用 |
| B 注册表 + 签名校验（采用） | 安全、可回滚 | 需维护 | **采用** |
| C 只内置 | 安全 | 扩展弱 | 不采用 |

- 选择理由：注册表能统一来源/版本/审计；
- 为什么不是 A：供应链不可控；
- 为什么不是 C：无法接入第三方；
- 新增问题与缓解：
  - 签名密钥泄露 → 轮换 + 审计；
  - 版本冲突 → semver + 显式回滚；
  - 半安装 → 事务/清理。
- 验证指标：未校验 100% 拒绝、回滚生效、半安装 0。

## 4. 总体方案

### 4.1 文字说明

**组成**：`Registry`（元数据）、`SignatureVerifier`（签名）、`Installer`（安装）、`McpRegistry`（MCP 登记）、`RollbackService`（回滚）。

**主路径**：管理员提交包 → 校验 manifest/签名/来源 → 写注册表 → 落盘 → 启用 → 记录版本；回滚切回旧版本指针，不删旧包。

**边界与失败点**：注册表不执行插件；安装失败回滚。失败点：签名失败（拒绝）、版本冲突（要求回滚）、半安装（清理）、MCP 不可信（拒绝）。

### 4.2 架构图

```mermaid
flowchart TB
    A["管理员"] --> R["Registry"]
    R --> V["SignatureVerifier"]
    V --> I["Installer"]
    I --> O[("对象存储/包")]
    I --> H["host/壳"]
    R --> M["McpRegistry"]
    R --> B["RollbackService"]
```

图后说明：

- 校验在写注册表前完成；
- 安装是原子操作，失败清理；
- 回滚只切版本指针；
- MCP 与普通插件共用来源校验。

### 4.3 组件职责

| 组件 | 职责 | 输入/输出 | 不负责 |
|---|---|---|---|
| Registry | 元数据/版本 | manifest → 记录 | 执行 |
| SignatureVerifier | 签名/来源 | 包 → 通过/拒绝 | 安装 |
| Installer | 落盘/启用/清理 | 包 → 安装结果 | 运行 |
| McpRegistry | server 登记 | server → 记录 | 调用 |
| RollbackService | 版本切换 | version → 结果 | 删除旧包 |

## 5. 关键流程

### 5.1 安装

**触发**：管理员安装/升级插件。
**参与方**：Registry、Verifier、Installer。
**步骤**：

1. 读取 manifest/包；
2. 校验 apiVersion/来源/签名；
3. 写注册表（installed）；
4. 落盘/解压；
5. 启用并记录版本。

**分支**：签名失败拒绝；版本已存在幂等；安装中断回滚清理。
**终态**：可启用；失败无半安装。

```mermaid
sequenceDiagram
    participant A as 管理员
    participant R as Registry
    participant V as Verifier
    participant I as Installer
    A->>R: install(pkg)
    R->>V: verify
    V-->>R: ok
    R->>I: write/enable
```

### 5.2 回滚

**触发**：新版本异常/管理员回滚。
**参与方**：RollbackService、Registry、Installer。
**步骤**：

1. 选择目标版本；
2. 校验旧包仍存在/签名；
3. 切换激活指针；
4. 重启/重载插件；
5. 写审计。

**分支**：旧包缺失拒绝；回滚失败保留当前版本。
**终态**：旧版本生效。

```mermaid
flowchart LR
    A["回滚"] --> B["选择版本"]
    B --> C{"旧包存在?"}
    C -->|"否"| D["拒绝"]
    C -->|"是"| E["切指针/重载"]
```

### 5.3 MCP 登记

- 登记 URL/命令、来源、签名；
- 远程必须 HTTPS，本地在沙箱；
- 发现工具并映射 capability/risk；
- 未通过校验不可用；
- 与插件安装共用审计。

## 6. 接口与数据

### 6.1 接口

| 类型 | 名称 | 入参/出参 | 错误 |
|---|---|---|---|
| HTTP | `GET/POST /api/admin/plugins` | manifest/包 → 记录 | `SIGNATURE_INVALID` |
| HTTP | `POST /api/admin/plugins/:id/rollback` | version → ok | `VERSION_MISSING` |
| HTTP | `POST /api/admin/mcp-servers` | server → 记录 | `SOURCE_UNTRUSTED` |

### 6.2 数据

| 数据 | 存储 | 键/索引 | 保留 |
|---|---|---|---|
| 注册表 | PG `plugin_registry` | id/version | 长期 |
| MCP server | PG `mcp_servers` | id/name | 长期 |
| 安装事件 | PG `plugin_events` | plugin/type | 90 天 |

## 7. 权限、安全与审计

- 安装/回滚需管理员；
- 来源/签名/权限审计；
- MCP 工具调用受 capability 约束；
- 未通过校验不进入加载链路；
- 包不可变，回滚不删除旧版本。

## 8. 失败、降级与可观测性

| 场景 | 行为 | 错误码 | 告警 |
|---|---|---|---|
| 签名失败 | 拒绝 | `SIGNATURE_INVALID` | 有 |
| 版本冲突 | 要求显式回滚 | `VERSION_CONFLICT` | 有 |
| 安装中断 | 清理半安装 | `INSTALL_FAILED` | 有 |
| MCP 不可用 | 工具不可用 | `MCP_UNAVAILABLE` | 有 |
| 来源不可信 | 拒绝 | `SOURCE_UNTRUSTED` | 有 |

可观测性：指标安装/回滚成功率、签名失败、MCP 可用性；日志 `pluginId/version/action`。

## 9. 性能与质量场景

| 场景/指标 | 目标 | 验证 |
|---|---|---|
| 安装 | ≤30s | 集成 |
| 未校验来源 | 100% 拒绝 | 安全 |
| 回滚 | 旧版本生效 | 故障 |
| MCP 故障 | 其他工具不受影响 | 用例 |

## 10. 部署、发布与回滚

| 组件 | 副本/资源 | 网络 | 依赖 |
|---|---|---|---|
| admin-service | 2+ | 内网 | PG/对象存储 |
| agent-service | 2+ | 内网 | 注册表 |

- 注册表 schema 只加不删；
- 回滚保留旧包；安装记录不删；
- 发布后验证：安装、回滚、MCP 登记。

## 11. 风险与开放问题

- 供应链投毒 → 签名+来源；
- 版本回退困难 → 保留旧包+显式回滚；
- MCP 冒名 → 来源校验+权限映射；
- 半安装 → 事务/清理；
- 开放问题：是否支持组织私有注册表（v1 单注册表，Owner：Plugin 组）。

## 12. 测试与验收

| 层级 | 覆盖 |
|---|---|
| 单元 | 签名、版本、回滚 |
| 集成 | 安装/启用/回滚 |
| 安全 | 未校验、伪造 |
| 故障 | 安装中断、MCP 不可用 |

验收：

- Given 未校验来源，Then 拒绝；
- Given 回滚，Then 旧版本生效；
- Given MCP 不可用，Then 降级；
- Given 签名失败，Then 拒绝安装。

## 13. 追溯与术语

| 需求 | 设计章节 |
|---|---|
| PLGM-001 | 4/6 |
| PLGM-002 | 4/5.1 |
| PLGM-003 | 4/5.1 |
| PLGM-004 | 4/5.2 |
| PLGM-005 | 4/7 |
| PLGM-006 | 4/5.3 |

术语：

- **注册表**：插件元数据/版本库；
- **签名**：来源与完整性证明；
- **semver**：语义化版本；
- **MCP Registry**：MCP server 登记。
