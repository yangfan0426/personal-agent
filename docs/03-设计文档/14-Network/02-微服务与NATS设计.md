# 微服务与 NATS 设计

> 状态：设计稿 · 负责人：边缘/服务组 · 关联需求：BE-001、MS-001、MS-002
> 上级：[总体设计](../01-总体设计.md) · Nginx：[01-Nginx流量与鉴权设计](01-Nginx流量与鉴权设计.md) · 事件：[02-Chat/01-消息与SSE](../02-Chat/01-消息与SSE设计.md)

## 1. 背景、目标与非目标

### 1.1 背景与问题

服务之间需要命令/事件通信。如果用 HTTP 内部调用：

- 流式/异步能力弱；
- 服务发现/重试要自己写；
- 多实例事件扇出困难。

如果用错 NATS 语义：

- 命令被重复消费；
- run 事件只到一个 gateway，其他连接收不到。

**不做的后果**：命令重复执行/漏执行；SSE 多实例漏流。

### 1.2 目标与非目标

目标：

- 命令用 request/reply，事件用 pub/sub；
- 命令用 queue group 竞争消费；
- run 事件广播到所有 gateway；
- 断连重连、超时/无 responder 明确；
- 服务间最小权限。

非目标：

- 不实现边缘（见 01）；
- 不实现业务状态机（见各域）；
- 不做 Kafka 级持久化（v1 NATS）。

### 1.3 约束与假设

- gateway 用 `ClientProxy.send/emit`；
- 业务服务用 `Transport.NATS`；
- 命令 queue group 按服务；
- `pa.run.*.events` 不设 queue group；
- 事件至少一次，消费端幂等。

## 2. 上下文与边界

| 外部系统/角色 | 关系 | 接口/协议 | 信任边界 |
|---|---|---|---|
| gateway | 发命令/订阅 | NATS | 内部 |
| 业务服务 | 消费/发事件 | NATS | 内部 |
| relay | 节点连接 | NATS/WSS | 内部 |
| NATS | 消息总线 | NATS | 内部 |

- 系统边界：本文负责服务间通信语义；不负责业务；
- 数据边界：消息不持久化为业务事实，事实在 PG/JSONL；
- 信任边界：只允许内部服务连接；subject 白名单。

## 3. 方案决策

| 方案 | 核心思路 | 代价/风险 | 结论 |
|---|---|---|---|
| A 原生 NATS 客户端 | 灵活 | 重复造轮子 | 不采用 |
| B Nest 微服务（采用） | 统一框架 | 需通配事件 | **采用** |
| C HTTP 内部调用 | 简单 | 弱流式/重试难 | 不采用 |

- 选择理由：Nest 与现有框架一致，NATS 支持请求/事件；
- 为什么不是 A：封装/类型/测试成本；
- 为什么不是 C：SSE/事件扇出不合适；
- 新增问题与缓解：
  - 广播风暴 → 按 runId 过滤；
  - 事件重复 → eventId/seq 幂等；
  - Subject 膨胀 → 命名规范。
- 验证指标：命令 RTT、事件不丢、多实例都能收流。

## 4. 总体方案

### 4.1 文字说明

**组成**：`ClientProxy`（gateway 发送）、`NatsTransport`（服务监听）、`QueueGroup`（命令竞争）、`Broadcast`（run 事件）。

**主路径**：gateway `send` 命令 → NATS → 服务 queue group 消费 → 返回；服务 `emit` 事件 → 订阅方；run 事件广播到所有 gateway。

**边界与失败点**：NATS 不存业务事实。失败点：断连（重连+重试）、无 responder（超时）、队列积压（扩容/告警）、广播丢失（重连重放）。

### 4.2 架构图

```mermaid
flowchart TB
    G["gateway"] -->|"send/emit"| N[("NATS")]
    N --> A["agent 组"]
    N --> S["session 组"]
    N -->|"广播 run.*"| G2["gateway 实例"]
```

图后说明：

- 命令用 queue group，同组只消费一次；
- run 事件不设 queue group，所有实例都收到；
- gateway 按本机 runId 过滤；
- 事件带 traceId/seq。

### 4.3 组件职责

| 组件 | 职责 | 输入/输出 | 不负责 |
|---|---|---|---|
| ClientProxy | 发命令/事件 | 请求 → 响应 | 业务 |
| NatsTransport | 监听/消费 | subject → handler | 存储 |
| QueueGroup | 竞争消费 | 命令 → 单实例 | 广播 |
| Broadcast | 事件扇出 | run 事件 → 各实例 | 去重 |

## 5. 关键流程

### 5.1 命令

**触发**：gateway 需要服务执行动作。
**参与方**：gateway、NATS、服务。
**步骤**：

1. `send(subject, payload)`；
2. NATS 投递给 queue group 中一个实例；
3. 服务处理并返回；
4. 超时/无 responder 报错；
5. gateway 决定重试/失败。

**分支**：超时不自动重试非幂等命令；无 responder 明确错误。
**终态**：命令执行一次。

```mermaid
sequenceDiagram
    participant G as gateway
    participant N as NATS
    participant S as 服务
    G->>N: send(cmd)
    N->>S: 投递(组内一个)
    S-->>G: reply
```

### 5.2 事件

**触发**：服务状态变化。
**参与方**：服务、NATS、订阅方。
**步骤**：

1. `emit(subject, event)`；
2. 所有订阅者收到；
3. 消费端按 eventId 幂等；
4. 失败记录/重试由业务决定；
5. 关键事件带 seq。

**分支**：重复事件忽略；订阅方离线不补（靠重放）。
**终态**：事件送达。

```mermaid
flowchart LR
    A["服务 emit"] --> B["NATS"]
    B --> C["订阅方1"]
    B --> D["订阅方2"]
```

### 5.3 断连与重连

- 客户端自动重连；
- 重连后重新订阅；
- 重试有上限；
- 队列积压告警；
- 广播丢失靠 gateway 重连重放补齐。

## 6. 接口与数据

### 6.1 接口

| 类型 | 名称 | 入参/出参 | 错误 |
|---|---|---|---|
| NATS | `pa.cmd.<svc>.<action>` | payload → reply | `TIMEOUT` |
| NATS | `pa.run.<id>.events` | event | — |
| NATS | `pa.event.<domain>.<type>` | event | — |

### 6.2 数据

| 数据 | 存储 | 键/索引 | 保留 |
|---|---|---|---|
| 消息 | NATS | subject | 瞬时 |
| 事件索引 | PG/JSONL | runId/seq | 随会话 |

## 7. 权限、安全与审计

- 服务间最小权限（NATS account+subject）；
- 越权 subject 拒绝并告警；
- 事件带 traceId/accountId；
- 关键事件可审计。

## 8. 失败、降级与可观测性

| 场景 | 行为 | 错误码 | 告警 |
|---|---|---|---|
| 断连 | 重连+重试 | `NATS_DISCONNECTED` | 有 |
| 无 responder | 超时 | `NO_RESPONDER` | 有 |
| 事件重复 | 幂等忽略 | — | 无 |
| 队列积压 | 扩容/告警 | `QUEUE_LAG` | 有 |

可观测性：命令 RTT、事件量、重连次数、积压；日志 `subject/traceId`。

## 9. 性能与质量场景

| 场景/指标 | 目标 | 验证 |
|---|---|---|
| 命令 RTT | p95 ≤50ms | 压测 |
| 多 gateway | 都能收流 | 集成 |
| 重复事件 | 只生效一次 | 用例 |
| 越权 subject | 拒绝 | 安全 |

## 10. 部署、发布与回滚

| 组件 | 副本/资源 | 网络 | 依赖 |
|---|---|---|---|
| NATS | 3 节点 | 内网 | — |
| gateway | 2+ | 内网 | NATS |
| 业务服务 | 2+ | 内网 | NATS/PG |

- Subject/schema 只加不删；
- 回滚保留旧版本；队列不迁移；
- 发布后验证：命令、事件、重连。

## 11. 风险与开放问题

- 广播风暴 → runId 过滤；
- 事件重复 → 幂等键；
- Subject 膨胀 → 命名规范；
- NATS 单点 → 集群+重连；
- 开放问题：是否需要持久化事件流（v2 评估，Owner：服务组）。

## 12. 测试与验收

| 层级 | 覆盖 |
|---|---|
| 单元 | subject/序列化 |
| 集成 | 命令/事件/重连 |
| 故障 | 断连/无 responder |
| 性能 | RTT/积压 |

验收：

- Given 两 gateway，Then 各自收流；
- Given queue group，Then 只消费一次；
- Given 断连，Then 重连恢复；
- Given 越权 subject，Then 拒绝。

## 13. 追溯与术语

| 需求 | 设计章节 |
|---|---|
| BE-001 | 4/5.1 |
| MS-001 | 4/5.1 |
| MS-002 | 4/5.2 |

术语：

- **send**：请求/响应；
- **emit**：事件发布；
- **queue group**：竞争消费组；
- **广播**：每个订阅者都收到。
