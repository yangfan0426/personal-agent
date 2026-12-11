# Desktop 与 Android 插件设计

> 状态：设计稿 · 负责人：Plugin 组 · 关联需求：PLUG-007、PLUG-008、DESK-010、DESK-012
> 上级：[总体设计](../01-总体设计.md) · UI：[02-UI插件设计](02-UI插件设计.md) · 调用：[08-Account/04-调用与审批](../08-Account/04-调用与审批设计.md)

## 1. 背景、目标与非目标

### 1.1 背景与问题

Desktop 有能力插件需要暴露本地能力（文件、shell、通知、剪贴板）。如果允许任意 native 能力：

- 插件可读写整个磁盘；
- 可执行任意命令；
- 可读取环境变量中的密钥。

Android 如果支持运行时第三方 UI 插件：

- 绕过商店审核；
- 动态代码安全/合规风险。

**不做的后果**：Desktop 成为提权入口；Android 违反平台政策。

### 1.2 目标与非目标

目标：

- Desktop 只暴露 allowlist 能力；
- 能力调用经 IPC 校验，高风险需审批；
- Android 用编译期模块扩展，不做运行时第三方代码；
- 版本与壳绑定，可回滚。

非目标：

- 不实现 UI 插件（见 02）；
- 不实现桌面工具本身（见 07-File/08-Account）；
- 不做 Android 热更新 UI。

### 1.3 约束与假设

- Desktop 能力桥在 preload，`contextIsolation=true`；
- allowlist 来自 manifest + 配置；
- IPC 校验 channel/参数；
- Android feature module 随签名包发布；
- 版本升级走应用更新，不动态加载。

## 2. 上下文与边界

| 外部系统/角色 | 关系 | 接口/协议 | 信任边界 |
|---|---|---|---|
| Desktop 壳 | 能力桥 | IPC | 受信 |
| 能力插件 | 声明 capabilities | manifest | 受信来源 |
| Android 壳 | 编译期模块 | 代码 | 受信 |
| 用户 | 审批 | 本地 UI | 账号 |

- 系统边界：本文负责“插件如何声明/调用本地能力”；不负责能力内部；
- 数据边界：能力调用审计在云端，配置在本地；
- 信任边界：插件代码受信但能力必须最小化。

## 3. 方案决策

| 方案 | 核心思路 | 代价/风险 | 结论 |
|---|---|---|---|
| A Desktop 任意 native 能力 | 强 | 危险 | 不采用 |
| B allowlist 能力桥（采用） | 安全、可控 | 能力受限 | **采用** |
| C Android 运行时插件 | 灵活 | 合规/安全风险 | 不采用 |

- 选择理由：能力必须显式声明/审批，不能默认全开；
- 为什么不是 A：一次越权可控制宿主；
- 为什么不是 C：违反商店政策且难审计；
- 新增问题与缓解：
  - 能力越权 → allowlist + IPC 校验；
  - 插件供应链 → 签名 + 受信来源；
  - 更新失败 → 签名 + 回滚。
- 验证指标：非 allowlist 100% 拒绝、IPC 越权 0、Android 无动态代码。

## 4. 总体方案

### 4.1 文字说明

**组成**：`CapabilityBridge`（能力桥）、`Allowlist`（白名单）、`IpcValidator`（校验）、`ModuleRegistry`（Android 模块）。

**主路径**：插件 manifest 声明 capabilities → 壳校验 allowlist → 插件调用 `window.pa.invoke` → preload IPC 校验 channel/参数 → 高风险审批 → 执行 → 审计。

**边界与失败点**：插件不直接访问 Node/宿主；Android 只加载随包模块。失败点：不在 allowlist（拒绝）、参数非法（拒绝）、审批拒绝（不执行）、模块缺失（降级）。

### 4.2 架构图

```mermaid
flowchart TB
    P["插件"] --> B["CapabilityBridge"]
    B --> A["Allowlist"]
    B --> V["IpcValidator"]
    V --> H["宿主能力"]
    H --> AU["审计"]
    M["Android 模块"] --> R["ModuleRegistry"]
```

图后说明：

- preload 只暴露受控方法，不暴露 `require`/`fs`；
- 每次调用校验 channel 与参数；
- 审批在宿主侧，插件无法绕过；
- Android 模块编译期注册，不动态加载。

### 4.3 组件职责

| 组件 | 职责 | 输入/输出 | 不负责 |
|---|---|---|---|
| CapabilityBridge | 暴露受控 API | 调用 → 结果 | 能力实现 |
| Allowlist | 允许集合 | manifest → 允许 | 审批 |
| IpcValidator | channel/参数校验 | 调用 → 通过/拒绝 | 执行 |
| ModuleRegistry | Android 模块注册 | 模块 → 导航/功能 | 动态加载 |

## 5. 关键流程

### 5.1 能力调用

**触发**：插件请求本地能力。
**参与方**：插件、Bridge、Allowlist、IpcValidator。
**步骤**：

1. 读取 manifest capabilities；
2. 校验是否在 allowlist；
3. 校验 channel/参数；
4. 高风险进入审批；
5. 执行并返回；
6. 写审计。

**分支**：不在 allowlist 拒绝；参数非法拒绝；审批拒绝不执行。
**终态**：成功返回或明确拒绝。

```mermaid
sequenceDiagram
    participant P as 插件
    participant B as Bridge
    participant V as Validator
    P->>B: invoke(capability,args)
    B->>V: check allowlist/args
    V-->>B: ok
    B-->>P: result
```

### 5.2 审批与执行

- 高风险能力（shell/写文件/设备）需用户批准；
- 审批展示参数摘要；
- 批准后一次性执行；
- 拒绝/超时终止；
- 执行结果写审计。

```mermaid
flowchart LR
    A["调用"] --> B{"高风险?"}
    B -->|"是"| C["审批"]
    C -->|"批准"| D["执行"]
    C -->|"拒绝"| E["终止"]
    B -->|"否"| D
```

### 5.3 Android 编译期模块

- 功能以 feature module 编译进签名包；
- 按需 feature delivery 下发；
- 导航注册在包内完成；
- 不加载第三方动态代码；
- 版本与壳绑定。

## 6. 接口与数据

### 6.1 接口

| 类型 | 名称 | 入参/出参 | 错误 |
|---|---|---|---|
| IPC | `capability.invoke` | capability/args → 结果 | `FORBIDDEN` |
| 内部 | `module.register` | moduleId → ok | — |
| 事件 | `capability.audit` | plugin/capability/result | — |

### 6.2 数据

| 数据 | 存储 | 键/索引 | 保留 |
|---|---|---|---|
| 插件能力 | PG `plugin_capabilities` | plugin/capability | 长期 |
| 调用审计 | PG `audit_logs` | plugin/capability | 合规 |

## 7. 权限、安全与审计

- 能力桥 allowlist + 审批；
- 调用审计；
- Android 不加载运行时第三方代码；
- 插件不能直接读密钥/环境变量；
- 能力随包签名，来源可校验。

## 8. 失败、降级与可观测性

| 场景 | 行为 | 错误码 | 告警 |
|---|---|---|---|
| 不在 allowlist | 拒绝 | `CAPABILITY_DENIED` | 有 |
| 审批拒绝 | 不执行 | `APPROVAL_DENIED` | 无 |
| 模块缺失 | 功能降级 | `MODULE_MISSING` | 有 |
| IPC 参数非法 | 拒绝 | `IPC_INVALID` | 有 |
| 更新失败 | 回滚 | `UPDATE_FAILED` | 有 |

可观测性：指标能力调用、拒绝、审批；日志 `pluginId/capability/decision`。

## 9. 性能与质量场景

| 场景/指标 | 目标 | 验证 |
|---|---|---|
| 能力调用 | p95 ≤100ms | 集成 |
| 非 allowlist | 100% 拒绝 | 安全 |
| IPC 越权 | 100% 拒绝 | 安全 |
| 模块缺失 | 可降级 | 用例 |

## 10. 部署、发布与回滚

| 组件 | 副本/资源 | 网络 | 依赖 |
|---|---|---|---|
| Desktop 壳 | 本地 | 公网/relay | 能力桥 |
| Android 壳 | 应用商店 | 公网 | 编译期模块 |

- 能力清单/版本随包；
- 回滚走应用更新；
- 发布后验证：调用、审批、拒绝、更新。

## 11. 风险与开放问题

- 能力越权 → allowlist+IPC；
- 插件供应链 → 签名+受信来源；
- Android 动态代码 → 仅编译期；
- 更新失败 → 签名+回滚；
- 开放问题：是否支持企业自定义能力（v1 不做，Owner：Plugin 组）。

## 12. 测试与验收

| 层级 | 覆盖 |
|---|---|
| 单元 | allowlist、IPC 校验 |
| 集成 | 调用/审批/审计 |
| 安全 | 越权、伪造 |
| 故障 | 模块缺失、更新失败 |

验收：

- Given 非 allowlist 能力，Then 拒绝；
- Given 审批，Then 执行并审计；
- Given Android，Then 无运行时插件；
- Given IPC 越权，Then 拒绝。

## 13. 追溯与术语

| 需求 | 设计章节 |
|---|---|
| PLUG-007 | 4/5.1 |
| PLUG-008 | 4/5.3 |
| DESK-010 | 4/5.2/7 |
| DESK-012 | 4/5.3 |

术语：

- **能力桥**：preload 暴露的受控 API；
- **allowlist**：允许的能力清单；
- **编译期模块**：随包发布的 Android 功能；
- **IPC 校验**：校验 channel/参数。
