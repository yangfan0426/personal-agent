# 扩展与 MCP 设计

> 状态：设计稿 · 负责人：Agent 组 · 关联需求：AGENT-018、AGENT-021
> 上级：[总体设计](../01-总体设计.md) · 权限：[04-权限与防越狱设计](04-权限与防越狱设计.md) · 工具：[02-工具与调度设计](02-工具与调度设计.md)

## 1. 背景、目标与非目标

### 1.1 背景与问题

内置工具无法覆盖所有外部系统（文档库、工单、浏览器、桌面应用）。如果每个集成都写死，扩展成本高；如果允许任意第三方代码直接接入，又会绕过权限与沙箱。

MCP 提供了统一的工具发现/调用协议，但“统一协议”不等于“可信”：

- 未登记的 server 可能返回恶意工具；
- 工具结果可能包含注入内容；
- 远程 server 可能访问内网；
- 浏览器/电脑使用可能越权操作。

**不做的后果**：每接一个系统就改一次 Agent；或为了扩展放开权限，导致越权与数据外泄。

### 1.2 目标与非目标

目标：

- 扩展可插拔，但必须登记、校验来源；
- MCP 工具与内置工具同一套权限/审批/审计；
- 浏览器在云沙箱、电脑使用仅 Desktop，均可拦截/回放；
- 工具结果按不可信数据处理。

非目标：

- 不实现 MCP 协议本身；
- 不实现浏览器自动化引擎；
- 不做第三方动态代码加载（Android 仅编译期模块）。

### 1.3 约束与假设

- 远程 MCP 必须 HTTPS；本地 MCP 在沙箱/受限用户下运行；
- 工具名统一前缀 `mcp:<server>:<tool>`；
- 只允许已登记且签名/来源校验通过的 server；
- 浏览器默认无内网访问；
- 电脑使用仅在 Desktop，走 workspace jail + 审批。

## 2. 上下文与边界

| 外部系统/角色 | 关系 | 接口/协议 | 信任边界 |
|---|---|---|---|
| MCP Server | 工具发现/调用 | stdio/HTTPS | 外部，不可信 |
| 浏览器沙箱 | 页面操作 | 内部 API | 隔离 |
| Desktop | 电脑使用 | 本地 IPC | 用户设备 |
| Policy | 权限/审批 | 内部 API | 内部 |
| 对象存储 | 截图/下载 | S3 | 内部 |

- 系统边界：本文负责“扩展接入与浏览器/电脑工具”；不负责工具调度（见 02）；
- 数据边界：MCP 元数据在 PG，截图/下载在对象存储；
- 信任边界：MCP 返回内容、网页内容、桌面 UI 内容均不可信。

## 3. 方案决策

| 方案 | 核心思路 | 代价/风险 | 结论 |
|---|---|---|---|
| A 直接接第三方 API | 每家单独集成 | 协议不一、权限难统一 | 不采用 |
| B 统一 MCP（采用） | 发现/调用标准化 | 需来源校验与进程隔离 | **采用** |
| C 任意插件代码 | 灵活 | 绕过权限/沙箱 | 不采用 |

- 选择理由：MCP 能统一工具发现/调用，减少适配成本；
- 为什么不是 A：集成数量线性增长，权限模型无法统一；
- 为什么不是 C：第三方代码可直接访问宿主；
- 新增问题与缓解：
  - 恶意 server → 登记 + 签名 + 权限映射；
  - 结果注入 → 清洗 + 不可信标记；
  - 浏览器越权 → 云沙箱 + 审批 + 禁内网。
- 验证指标：未登记来源 100% 拒绝；浏览器内网 100% 阻断；MCP 超时可取消。

## 4. 总体方案

### 4.1 文字说明

**组成**：`McpRegistry`（登记/版本）、`SourceValidator`（来源/签名）、`McpClient`（握手/发现/调用）、`BrowserTool`（云浏览器）、`ComputerUse`（桌面 UI 自动化）。

**主路径**：管理员登记 MCP server → 校验来源/签名 → 连接并 `tools/list` → 工具映射为 capability/risk → Agent 调用时走统一调度（校验/审批）→ 结果清洗后回填。浏览器与电脑使用作为特殊工具，走各自的沙箱与审批。

**边界与失败点**：MCP 只是工具来源，不绕过 Policy；本地 MCP 进程与业务服务隔离。失败点：server 不可达、工具不存在、调用超时、来源不可信、浏览器访问内网、桌面越权。失败一律拒绝并审计。

### 4.2 架构图

```mermaid
flowchart TB
    A["Agent/Dispatcher"] --> D["McpClient"]
    D --> R["McpRegistry"]
    R --> SV["SourceValidator"]
    D --> M["MCP Server"]
    M --> D
    A --> B["BrowserTool"]
    B --> BS["浏览器沙箱"]
    A --> C["ComputerUse"]
    C --> DJ["Desktop jail"]
    D --> P["Policy"]
```

图后说明：

- 所有 MCP 工具先映射为 capability/risk，再走统一调度；
- 浏览器与电脑使用不经过 MCP，但共用权限/审计；
- 本地 MCP 进程运行在受限用户/沙箱内；
- 结果清洗后才进入上下文。

### 4.3 组件职责

| 组件 | 职责 | 输入/输出 | 不负责 |
|---|---|---|---|
| McpRegistry | 登记/版本/状态 | server 配置 → 记录 | 调用 |
| SourceValidator | 签名/来源校验 | server → 通过/拒绝 | 工具执行 |
| McpClient | 握手/发现/调用 | server/tool → 结果 | 权限判断 |
| BrowserTool | 页面导航/点击/截图 | URL/动作 → 截图/DOM | 页面业务逻辑 |
| ComputerUse | 桌面 UI 操作 | 动作 → 结果 | 宿主权限提升 |

## 5. 关键流程

### 5.1 注册与发现

**触发**：管理员登记 MCP server。
**参与方**：McpRegistry、SourceValidator、MCP Server、PG。
**步骤**：

1. 提交 URL/命令、来源、版本；
2. 校验来源/签名/allowlist；
3. 连接并 `initialize`，取 capabilities；
4. `tools/list`，缓存 TTL；
5. 工具映射为 `mcp:<server>:<tool>`，写 capability/risk；
6. 状态置为 active。

**分支**：来源不可信拒绝；连接失败重试 1 次；工具冲突按前缀区分。
**终态**：可被 Agent 调用；失败不进入注册表。

```mermaid
sequenceDiagram
    participant AD as 管理员
    participant R as McpRegistry
    participant V as SourceValidator
    participant M as MCP Server
    AD->>R: register(url, source)
    R->>V: verify
    V-->>R: ok
    R->>M: initialize
    M-->>R: capabilities
    R->>M: tools/list
    M-->>R: tools
    R-->>AD: registered
```

### 5.2 工具调用

**触发**：Agent 选择 MCP 工具。
**参与方**：Dispatcher、Policy、McpClient、MCP Server。
**步骤**：

1. 按前缀解析 server/tool；
2. 走统一校验/审批（见 02/04）；
3. `tools/call` 带超时/取消；
4. 结果大小限制，超出截断；
5. 错误转内部错误码；
6. 结果清洗后回填。

**分支**：server 不可达 `MCP_UNAVAILABLE`；工具不存在 `MCP_TOOL_NOT_FOUND`；超时 `MCP_TIMEOUT`。
**终态**：成功返回；失败不重试非幂等调用。

### 5.3 浏览器与电脑使用

- 浏览器只在云沙箱，禁止访问内网/元数据；
- 页面内容清洗，防注入；
- 点击/输入按风险审批；
- 截图/下载落对象存储，带 ACL；
- 电脑使用仅 Desktop，走 workspace jail + 审批；
- 所有动作写审计，可回放。

## 6. 接口与数据

### 6.1 接口

| 类型 | 名称 | 入参/出参 | 错误 |
|---|---|---|---|
| 内部 | `mcp.register` | url/source → serverId | `MCP_SOURCE_UNTRUSTED` |
| 内部 | `mcp.call` | server/tool/args → result | `MCP_TIMEOUT` |
| 内部 | `browser.act` | URL/action → artifact | `BROWSER_BLOCKED` |
| 内部 | `computer.act` | action → result | `COMPUTER_FORBIDDEN` |

### 6.2 数据

| 数据 | 存储 | 键/索引 | 保留 |
|---|---|---|---|
| MCP server | PG `mcp_servers` | id/name/status | 长期 |
| 工具映射 | PG `mcp_tools` | server/tool | 随版本 |
| 调用记录 | PG `tool_calls` | runId/callId | 90 天 |
| 截图/下载 | S3 | account/run | 30 天 |

配置：`MCP_CONNECT_TIMEOUT_MS`、`MCP_CALL_TIMEOUT_MS`、`MCP_MAX_RESULT_BYTES`、`MCP_ALLOW_INSECURE=false`。

## 7. 权限、安全与审计

- 只允许已登记、签名/来源通过的 server；
- MCP 工具映射为 capability/risk，走统一 Policy；
- 浏览器禁内网、禁下载可执行文件；
- 电脑使用需用户授权与逐次审批；
- 审计：登记/发现/调用/拒绝/浏览器动作/电脑使用。

## 8. 失败、降级与可观测性

| 场景 | 行为 | 错误码 | 告警 |
|---|---|---|---|
| server 不可达 | 失败，不重试无限 | `MCP_UNAVAILABLE` | 有 |
| 工具不存在 | 拒绝 | `MCP_TOOL_NOT_FOUND` | 有 |
| 调用超时 | 取消 | `MCP_TIMEOUT` | 有 |
| 来源不可信 | 拒绝并告警 | `MCP_SOURCE_UNTRUSTED` | 有 |
| 浏览器被阻断 | 拒绝 | `BROWSER_BLOCKED` | 有（异常） |
| 电脑使用禁止 | 拒绝 | `COMPUTER_FORBIDDEN` | 有 |

可观测性：指标 MCP 调用量/失败率/延迟、浏览器阻断、电脑使用次数；日志 `server/tool/status/duration`。

## 9. 性能与质量场景

| 场景/指标 | 目标 | 验证 |
|---|---|---|
| MCP 发现 | p95 ≤1s | 集成 |
| 工具调用开销 | p95 ≤100ms（不含执行） | 压测 |
| 未登记来源 | 100% 拒绝 | 安全 |
| 浏览器内网 | 100% 阻断 | 安全 |
| 超时取消 | 无残留 | 故障 |

## 10. 部署、发布与回滚

| 组件 | 副本/资源 | 网络 | 依赖 |
|---|---|---|---|
| agent-service（含 McpClient） | 2+ | 内网/受控出网 | MCP server |
| 浏览器沙箱 | 按需 | 默认无内网 | 对象存储 |

- server 配置/工具映射版本化；
- 回滚保留旧映射；本地 MCP 进程随版本重启；
- 发布后验证：注册、发现、调用、超时、阻断。

## 11. 风险与开放问题

- 恶意 MCP server → 登记+签名+权限映射；
- 浏览器提示注入 → 清洗+审批+沙箱；
- 电脑使用越界 → 仅 Desktop jail + 审批；
- 结果过大 → 上限+截断+对象存储；
- 开放问题：是否引入 MCP server 沙箱池（Owner：Agent 组）。

## 12. 测试与验收

| 层级 | 覆盖 |
|---|---|
| 单元 | 来源校验、前缀解析、截断 |
| 集成 | 注册/发现/调用/超时 |
| 安全 | 未登记来源、浏览器内网、注入 |
| 故障 | server 不可达、调用超时 |

验收：

- Given 未登记 server，Then 拒绝；
- Given MCP 工具，Then 走统一权限/审批；
- Given 浏览器访问内网，Then 阻断；
- Given 电脑使用，Then 仅 Desktop 且需审批。

## 13. 追溯与术语

| 需求 | 设计章节 |
|---|---|
| AGENT-018 | 4/5.1/7 |
| AGENT-021 | 5.3/7 |

术语：

- **MCP**：模型上下文协议，统一工具接入；
- **SourceValidator**：来源/签名校验；
- **浏览器沙箱**：隔离的云端浏览器；
- **电脑使用**：Desktop 上的 UI 自动化。
