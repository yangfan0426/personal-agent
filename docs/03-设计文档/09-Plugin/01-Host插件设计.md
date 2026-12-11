# Host 插件设计

> 状态：设计稿 · 负责人：Plugin 组 · 关联需求：PLUG-001、PLUG-002、PLUG-003、BE-009
> 上级：[总体设计](../01-总体设计.md) · UI：[02-UI插件设计](02-UI插件设计.md) · 注册表：[04-注册表与MCP设计](04-注册表与MCP设计.md)

## 1. 背景、目标与非目标

### 1.1 背景与问题

Agent 的工具/Provider/提示词需要可扩展。如果每个扩展都改核心代码：

- 发布频繁、耦合高；
- 第三方无法接入；
- 失败会影响主进程。

如果允许任意插件进程内执行：

- 插件崩溃拖垮宿主；
- 插件可读会话/密钥。

**不做的后果**：扩展成本高；或插件成为安全漏洞。

### 1.2 目标与非目标

目标：

- 提供稳定 Host 插件 SDK；
- 插件注册工具/Provider/提示词，卸载可回滚；
- 单插件失败不影响核心；
- 只加载受信来源。

非目标：

- 不实现 UI 插件（见 02）；
- 不实现安装/版本管理（见 04）；
- 不做沙箱化第三方插件（v1 受信）。

### 1.3 约束与假设

- Host 插件与 agent-service 同进程，受信执行；
- 注册通过 Cordis `ctx.effect`，卸载自动回滚；
- manifest 声明 id/version/apiVersion/config schema；
- v1 不支持热更新代码；
- 插件不能直接读会话存储。

## 2. 上下文与边界

| 外部系统/角色 | 关系 | 接口/协议 | 信任边界 |
|---|---|---|---|
| agent-service | 宿主 | 进程内 | 受信 |
| 插件包 | 加载 | 文件/包 | 受信来源 |
| 注册表 | 版本/来源 | 内部 | 管理员 |
| PG | 实例状态 | SQL | 内部 |

- 系统边界：本文负责“Host 插件加载/运行/卸载”；不负责分发与 UI；
- 数据边界：实例状态在 PG，插件包在本地/对象存储；
- 信任边界：插件代码受信但需隔离失败。

## 3. 方案决策

| 方案 | 核心思路 | 代价/风险 | 结论 |
|---|---|---|---|
| A 全功能进程内插件 | 简单 | 崩溃/越权风险 | 不采用 |
| B 受信 Host 插件 + UI 插件分离（采用） | 边界清晰 | 能力受限 | **采用** |
| C 沙箱插件 | 安全 | 难用/性能差 | v1 不用 |

- 选择理由：v1 插件来源受控，进程内换开发效率；
- 为什么不是 A：无隔离、权限过大；
- 为什么不是 C：插件需要访问宿主 API，沙箱成本高；
- 新增问题与缓解：
  - 插件崩溃 → try/catch + 失败隔离；
  - 供应链 → 受信来源 + 签名；
  - 配置泄露 → 脱敏。
- 验证指标：单插件失败核心可用、卸载无残留、未受信拒绝。

## 4. 总体方案

### 4.1 文字说明

**组成**：`PluginHost`（加载/启停）、`ConfigValidator`（配置）、`EffectRegistry`（注册/回滚）、`BuiltinLoader`（内置）。

**主路径**：启动时读取 manifest → 校验 apiVersion/config → `ctx.use(plugin)` → `apply` 注册工具/Provider/提示词 → 记录状态；禁用时 dispose 并按 effect 回滚。

**边界与失败点**：插件不直接读写会话；失败只影响自身。失败点：配置非法（error）、版本不兼容（拒绝）、运行异常（记录不自动卸载）、卸载失败（残留告警）。

### 4.2 架构图

```mermaid
flowchart TB
    M["manifest"] --> H["PluginHost"]
    H --> V["ConfigValidator"]
    H --> E["EffectRegistry"]
    E --> T["工具/Provider/提示词"]
    H --> DB[("PG plugin_instances")]
    B["BuiltinLoader"] --> H
```

图后说明：

- manifest 是唯一入口，版本不兼容直接拒绝；
- 所有注册都通过 effect，卸载可回滚；
- 实例状态可查，失败不影响其他插件；
- 内置插件走同一加载路径。

### 4.3 组件职责

| 组件 | 职责 | 输入/输出 | 不负责 |
|---|---|---|---|
| PluginHost | 加载/启停/隔离 | manifest → 实例 | 插件逻辑 |
| ConfigValidator | 配置校验 | config/schema → 通过/错误 | 运行 |
| EffectRegistry | 注册/回滚 | effect → 注册项 | 版本 |
| BuiltinLoader | 内置插件 | 列表 → 实例 | 第三方 |

## 5. 关键流程

### 5.1 加载插件

**触发**：服务启动/管理员启用。
**参与方**：PluginHost、ConfigValidator、注册表。
**步骤**：

1. 读取 manifest；
2. 校验 apiVersion/来源/签名；
3. 校验配置 schema；
4. `ctx.use(plugin)`；
5. 记录 loaded/error。

**分支**：版本不兼容拒绝；配置非法 error；重复 id 拒绝。
**终态**：插件可用或明确失败。

```mermaid
sequenceDiagram
    participant H as PluginHost
    participant V as Validator
    H->>V: validate(manifest/config)
    V-->>H: ok
    H->>H: ctx.use(plugin)
```

### 5.2 注册与回滚

- `apply(ctx)` 中通过 `ctx.effect` 注册；
- 工具/Provider/提示词带插件前缀，避免冲突；
- 禁用时逆序 dispose；
- 卸载失败记录残留；
- 单插件异常不影响其他。

```mermaid
flowchart LR
    A["apply"] --> B["effect 注册"]
    B --> C["工具/Provider"]
    C --> D["禁用"]
    D --> E["逆序回滚"]
```

### 5.3 失败隔离

- 单插件 try/catch，标记 error；
- 核心工具/Provider 仍可用；
- 运行异常记录，不自动卸载；
- 管理员可手动禁用/重启。

## 6. 接口与数据

### 6.1 接口

| 类型 | 名称 | 入参/出参 | 错误 |
|---|---|---|---|
| 内部 | `plugin.load` | manifest → 实例 | `INCOMPATIBLE` |
| 内部 | `plugin.disable` | pluginId → ok | `NOT_FOUND` |
| HTTP | `GET /api/admin/plugins` | — → 列表 | — |

### 6.2 数据

| 数据 | 存储 | 键/索引 | 保留 |
|---|---|---|---|
| 插件实例 | PG `plugin_instances` | pluginId/version | 长期 |
| 事件 | PG `plugin_events` | plugin/type | 90 天 |

## 7. 权限、安全与审计

- 只加载受信包；
- 启停/重载审计；
- 插件不能直接读会话存储；
- 管理员可禁用单个插件；
- 配置中的密钥脱敏。

## 8. 失败、降级与可观测性

| 场景 | 行为 | 错误码 | 告警 |
|---|---|---|---|
| 配置非法 | error 隔离 | `CONFIG_INVALID` | 有 |
| 版本不兼容 | 拒绝 | `INCOMPATIBLE` | 有 |
| 运行异常 | 记录不卸载 | `PLUGIN_ERROR` | 有 |
| 卸载失败 | 残留告警 | `DISPOSE_FAILED` | 有 |
| 重复 id | 拒绝 | `DUPLICATE_ID` | 有 |

可观测性：指标插件数、error 数、effect 残留；日志 `pluginId/version/state`。

## 9. 性能与质量场景

| 场景/指标 | 目标 | 验证 |
|---|---|---|
| 插件加载 | p95 ≤1s | 启动 |
| 单插件失败 | 核心可用 | 故障 |
| 禁用 | 注册移除 | 集成 |
| 未受信 | 拒绝 | 安全 |

## 10. 部署、发布与回滚

| 组件 | 副本/资源 | 网络 | 依赖 |
|---|---|---|---|
| agent-service | 2+ | NATS 内网 | 插件包 |

- 插件版本/API 版本化；
- 回滚保留旧版本；v1 不支持热更新；
- 发布后验证：加载、注册、禁用、隔离。

## 11. 风险与开放问题

- 进程内崩溃 → try/catch + 隔离；
- 供应链 → 受信 + 签名；
- 配置泄露 → 脱敏；
- 版本冲突 → apiVersion + 语义化版本；
- 开放问题：是否引入插件进程隔离（v2 评估，Owner：Plugin 组）。

## 12. 测试与验收

| 层级 | 覆盖 |
|---|---|
| 单元 | manifest/config、effect |
| 集成 | 加载/启用/禁用 |
| 安全 | 未受信、越权 |
| 故障 | 插件崩溃、卸载失败 |

验收：

- Given 插件失败，Then 核心可用；
- Given 禁用，Then 注册移除；
- Given 非法 manifest，Then 拒绝；
- Given 版本不兼容，Then 拒绝加载。

## 13. 追溯与术语

| 需求 | 设计章节 |
|---|---|
| PLUG-001 | 4/5.2 |
| PLUG-002 | 4/5.1 |
| PLUG-003 | 4/6 |
| BE-009 | 6/8 |

术语：

- **manifest**：插件元数据/权限/版本；
- **effect**：可回滚的注册；
- **Host 插件**：进程内受信插件；
- **内置插件**：随服务发布的插件。
