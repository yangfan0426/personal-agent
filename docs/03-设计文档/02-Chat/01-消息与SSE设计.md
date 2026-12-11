# 消息与 SSE 设计

> 状态：设计稿 · 负责人：Chat 组 · 关联需求：CHAT-001、CHAT-002、CHAT-003、CHAT-004、CHAT-005
> 前端：WEB-005/006/007、AND-002/003/006/012、DESK-005
> 上级：[总体设计](../01-总体设计.md) · 会话日志：[05-会话日志与租约设计](05-会话日志与租约设计.md)

## 1. 背景、目标与非目标

### 1.1 背景与问题

聊天是流式输出：模型逐 token 生成，工具调用穿插其中。HTTP 短连接无法持续推送；客户端还可能断网、切后台、多端同时在线。

如果流式通道设计不当，会出现：

- 事件乱序/重复，前端重复渲染；
- 断线后无法续传，只能重新生成；
- 慢客户端拖垮 gateway 内存；
- 多 gateway 实例时，事件只到其中一台，其他连接收不到。

**不做的后果**：用户看到“卡住/重复/丢消息”，长回答体验不可用。

### 1.2 目标与非目标

目标：

- 事件不丢、不乱序、可去重；
- 断线可用 `Last-Event-ID` 续传；
- 取消能终止上游 run；
- 多 gateway 实例都能服务本机连接；
- 慢客户端有背压保护。

非目标：

- 不实现 Agent 循环（见 01-Agent/01）；
- 不实现消息持久化格式（见 05）；
- 不做双向实时协作（WebSocket 不在 v1）。

### 1.3 约束与假设

- 事件 `seq` 在 run 内从 1 递增，SSE `id=runId:seq`；
- gateway 广播订阅 `pa.run.*.events`，不使用 queue group；
- 15s 心跳、60s 无事件判超时；
- 每个连接有 pending 上限（默认 1000 条/8MB）；
- 事件至少一次投递，客户端/网关按 seq 去重。

## 2. 上下文与边界

| 外部系统/角色 | 关系 | 接口/协议 | 信任边界 |
|---|---|---|---|
| Web/Android/Desktop | 发送/订阅/取消 | HTTPS/SSE | 已鉴权 |
| gateway | 收消息、建流、转发 | 内部 | 内部 |
| agent-service | 执行、发事件 | NATS | 内部 |
| session-service | 追加消息/租约 | NATS | 内部 |
| 对象存储/JSONL | 事件重放 | S3 | 内部 |

- 系统边界：本文负责“收消息、建流、转发、取消、重放”；不构建上下文、不跑模型；
- 数据边界：消息正文在 JSONL，事件索引在 PG；
- 信任边界：只接受边缘注入的身份；事件内容不信任前端。

## 3. 方案决策

| 方案 | 核心思路 | 代价/风险 | 结论 |
|---|---|---|---|
| A 轮询 | 定时拉取 | 延迟高、浪费请求 | 不采用 |
| B SSE 单向下发（采用） | 服务端推送，可重连 | 需心跳与重放 | **采用** |
| C WebSocket 双向 | 全双工 | 代理兼容/复杂度高 | v1 不用 |

- 选择理由：聊天主要是服务端→客户端单向流；SSE 简单、可走 HTTP、易重连；
- 为什么不是 A：首 token 延迟不可接受；
- 为什么不是 C：取消/发送可走独立 HTTP，不需要全双工；
- 新增问题与缓解：
  - 代理缓冲 → 边缘关闭 buffering/gzip；
  - 事件重复 → seq 去重；
  - 多实例 → 广播订阅 + 本机过滤。
- 验证指标：首事件 p95 ≤1s；断线重放不重不漏；1k 并发 SSE 内存可控。

## 4. 总体方案

### 4.1 文字说明

**组成**：`MessageHandler`（校验/追加）、`RunStarter`（申请租约/发 run）、`Subscription`（订阅 run 事件）、`SseWriter`（写流）、`ReplayService`（补发）、`Heartbeat`（保活）、`CancelHandler`。

**主路径**：客户端 POST 消息 → 校验归属/限流 → session append → 申请租约 → 订阅 run → 发 run 命令 → 返回 ack 并建立 SSE → 事件按 seq 写入连接 → 终态关闭。

**边界与失败点**：gateway 不持久化消息，只转发；事件来自 agent，gateway 只排序/去重。失败点：租约冲突（409）、订阅失败（不回 ack）、慢客户端（断开并取消）、上游超时（发 error 终态）、重放缺口（提示重新加载）。

### 4.2 架构图

```mermaid
flowchart TB
    C["客户端"] -->|"POST messages"| G["gateway"]
    G -->|"append/lease"| S["session"]
    G -->|"run"| A["agent"]
    A -->|"pa.run.*.events"| G
    G -->|"SSE"| C
    C -->|"Last-Event-ID"| R["ReplayService"]
    R --> G
```

图后说明：

- 先订阅再发 run，避免漏掉首事件；
- 事件广播到所有 gateway，只有本机有连接的实例处理；
- 重放从 PG 索引/JSONL 读取，不重新生成；
- 取消走独立 HTTP，不复用 SSE 连接。

### 4.3 组件职责

| 组件 | 职责 | 输入/输出 | 不负责 |
|---|---|---|---|
| MessageHandler | 校验/追加/限流 | POST → ack | 执行 run |
| RunStarter | 租约/发 run | 会话 → runId | 事件内容 |
| Subscription | 按 runId 订阅 | runId → 事件流 | 持久化 |
| SseWriter | 写 SSE/心跳/背压 | 事件 → bytes | 重放 |
| ReplayService | 按 Last-Event-ID 补发 | lastId → 事件 | 生成 |
| CancelHandler | 取消 run | runId → ok | 清理沙箱 |

## 5. 关键流程

### 5.1 发送消息并建立流

**触发**：客户端发送消息，期望流式回答。
**参与方**：客户端、gateway、session、agent。
**步骤**：

1. 校验 token/会话归属/限流；
2. session append（eventId 去重）；
3. 申请租约，失败 409；
4. gateway 订阅 `pa.run.<runId>.events`；
5. 发 `pa.cmd.agent.run`，返回 ack（runId）；
6. 事件按 seq 写 SSE；终态关闭。

**分支**：鉴权失败 401；租约冲突 409；订阅失败返回 503，不建流；重复请求按 idempotency key 返回已有 run。
**终态**：done/error 后关闭；取消则 cancelled。

```mermaid
sequenceDiagram
    participant C as 客户端
    participant G as gateway
    participant S as session
    participant A as agent
    C->>G: POST messages
    G->>S: append + lease
    S-->>G: ok
    G->>A: run
    A-->>G: events(runId:seq)
    G-->>C: SSE
```

### 5.2 断线重连与重放

**触发**：SSE 断开，客户端带 `Last-Event-ID` 重连。
**参与方**：客户端、gateway、ReplayService、session/PG。
**步骤**：

1. 解析 `Last-Event-ID` 的 runId/seq；
2. 校验 run 归属与本机是否仍有流；
3. 从 PG `session_events`/JSONL 读取 seq 之后的事件；
4. 逐条补发，再切换到实时订阅；
5. 若缺口超出保留范围，返回 `REPLAY_GAP`，前端重新加载会话。

**分支**：run 已终态 → 补发终态后关闭；lastId 非法 → 从最近快照开始。
**终态**：补发完成，继续实时流。

```mermaid
flowchart LR
    A["断线"] --> B["带 Last-Event-ID 重连"]
    B --> C["校验归属"]
    C --> D["读取 seq 之后事件"]
    D -->|"缺口"| E["REPLAY_GAP，重新加载"]
    D -->|"完整"| F["补发 + 实时订阅"]
```

### 5.3 取消与背压

- 客户端断开 → gateway 发 cancel → agent 终止模型/工具 → 释放租约；
- 用户点停止 → 同 cancel；
- 慢客户端：pending 超阈值（1000 条/8MB）→ 断开连接并取消 run，防止内存失控；
- 心跳 15s `: ping`；60s 无事件判超时，客户端重连补发。

```mermaid
sequenceDiagram
    participant C as 客户端
    participant G as gateway
    participant A as agent
    C->>G: 断开/停止
    G->>A: cancel(runId)
    A-->>G: cancelled
    G->>G: close stream
```

## 6. 接口与数据

### 6.1 接口

| 类型 | 名称 | 入参/出参 | 错误 |
|---|---|---|---|
| HTTP | `POST /api/sessions/:id/messages` | content/idempotencyKey → runId | `SESSION_BUSY` |
| SSE | `GET /api/runs/:runId/events` | Last-Event-ID → events | `REPLAY_GAP` |
| HTTP | `POST /api/runs/:runId/cancel` | — → ok | `RUN_NOT_FOUND` |

事件类型：`state`、`delta`、`tool-call`、`tool-result`、`done`、`error`；`id=runId:seq`。

### 6.2 数据

| 数据 | 存储 | 键/索引 | 保留 |
|---|---|---|---|
| 消息 | JSONL | sessionId/seq | 随会话 |
| 事件索引 | PG `session_events` | `(session_id,event_id)`、`(session_id,seq)` | 随会话 |
| 运行态连接 | gateway 内存 | runId→conn | 断开即清 |

## 7. 权限、安全与审计

- 仅会话归属可订阅/取消；
- 订阅时校验 `accountId/projectId`；
- gateway 只信任边缘身份头；
- 事件不含其他账号数据；
- 审计：取消、断开、重放缺口（可选）。

## 8. 失败、降级与可观测性

| 场景 | 行为 | 错误码 | 告警 |
|---|---|---|---|
| 代理缓冲 | 边缘关闭 buffering/gzip | — | 有（首帧慢） |
| 断线 | Last-Event-ID 补发 | — | 无 |
| 无事件 60s | 标记超时并关闭 | `STREAM_TIMEOUT` | 有 |
| 重放缺口 | 提示重新加载 | `REPLAY_GAP` | 有 |
| 慢客户端 | 断开并取消 | `CLIENT_SLOW` | 有 |
| 订阅失败 | 不建流 | `SUBSCRIBE_FAILED` | 有 |

可观测性：指标活跃 SSE、首事件延迟、重放次数、pending 峰值；日志 `runId/sessionId/seq/duration`。

## 9. 性能与质量场景

| 场景/指标 | 目标 | 验证 |
|---|---|---|
| SSE 首事件 | p95 ≤1s | e2e |
| 断线重放 | 不重不漏 | 集成 |
| 1k 并发 SSE | 内存可控 | 压测 |
| 单 gateway 故障 | 其他实例可服务 | 混沌 |
| 慢客户端 | 不拖垮 gateway | 故障测试 |

## 10. 部署、发布与回滚

| 组件 | 副本/资源 | 网络 | 依赖 |
|---|---|---|---|
| gateway | 2+，按连接扩 | 公网/NATS | NATS/session/agent |
| 边缘 Nginx | 2 | 公网 | gateway |

- gateway 无状态，滚动发布逐副本；
- 事件 schema 只加不删；
- 回滚保留旧版本；存量连接重连后继续；
- 发布后验证：首事件、重放、取消、多实例。

## 11. 风险与开放问题

- 代理缓冲 → 边缘配置 + 首帧监控；
- 事件重复 → seq 去重；
- 半开连接 → ping + 超时；
- 广播丢失 → 广播订阅 + 重连重放；
- 开放问题：是否引入 WebSocket 做双向协作（v1 不做，Owner：Chat 组）。

## 12. 测试与验收

| 层级 | 覆盖 |
|---|---|
| 单元 | seq 排序、去重、背压 |
| 集成 | 发送→流、断线重放、取消 |
| e2e | 三端聊天、停止、切后台 |
| 压测 | 1k SSE、慢客户端 |

验收：

- Given 断线重连，Then 只补缺失事件；
- Given 乱序，Then 按 seq 排序；
- Given 取消，Then 上游终止且 partial 落盘；
- Given 慢客户端，Then pending 达阈值断开。

## 13. 追溯与术语

| 需求 | 设计章节 |
|---|---|
| CHAT-001 | 5.1/6 |
| CHAT-002 | 4/5.1 |
| CHAT-003 | 5.3 |
| CHAT-004 | 5.3 |
| CHAT-005 | 5.2 |

术语：

- **SSE**：服务端单向事件流；
- **seq**：run 内事件序号；
- **Last-Event-ID**：重连补发起点；
- **背压**：未发送事件堆积的抑制。
