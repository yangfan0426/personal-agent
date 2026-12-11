# 5. NATS 消息层与 Run 协议

> 所属：[架构设计](../00-索引.md) · 状态：设计稿，尚未实现。

## 5.1 客户端选择

服务统一使用 NestJS 标准微服务能力：`@nestjs/microservices` + `Transport.NATS`。

- gateway 是 Nest HTTP 应用，通过 `ClientProxy.send/emit` 调用下游微服务；
- agent/session/account/project/file/admin 用 `NestFactory.createMicroservice` 启动，
  用 `@MessagePattern` 处理命令、`@EventPattern` 消费事件；
- queue group 用 `options.queue`（如 `agent`），由 NATS 做同组竞争消费；
- per-run 事件不再按请求动态订阅：gateway 用
  `@EventPattern('pa.run.*.events')` **订阅一次**，按 `runId` 分发到本机 SSE 连接；
- 该 `pa.run.*.events` 订阅**不设 queue group**：NATS 广播到每个 gateway 实例，
  每个实例只把 `runId` 命中本机 SSE 连接的事件写入对应连接，其余丢弃。
  若误加 queue group，多实例下只有一个实例能收到流，其他实例的 SSE 会静默挂起；
- 类型化客户端封装在 `packages/messaging`（对 `ClientProxy` 的薄包装），不另造
  `NatsBus`，也不绕过 Nest 传输层。

这与 Nginx **不冲突**：Nginx 只做流量、鉴权、上游数据；Nest 微服务只做业务。

```ts
const app = await NestFactory.createMicroservice(AppModule, {
  transport: Transport.NATS,
  options: {
    servers: [process.env.NATS_URL],
    queue: 'agent',
  },
})
```

## 5.2 Subject 命名

| Subject | 方向 | 模式 | 说明 |
|---|---|---|---|
| `pa.rpc.session.create` | gateway → session | request/reply | 创建会话 |
| `pa.rpc.session.get` | gateway/agent → session | request/reply | 读取会话 + 消息 |
| `pa.rpc.session.list` | gateway → session | request/reply | 摘要列表 |
| `pa.rpc.session.update` | gateway → session | request/reply | 标题/预设 |
| `pa.rpc.session.delete` | gateway → session | request/reply | 删除 |
| `pa.rpc.session.append` | agent → session | request/reply | 追加消息/工具事件 |
| `pa.rpc.session.lease` | agent → session | request/reply | `acquire/renew/release` 复用 |
| `pa.rpc.agent.presets` | gateway → agent | request/reply | 预设列表/重载 |
| `pa.rpc.agent.models` | gateway → agent | request/reply | provider 列表 |
| `pa.rpc.agent.tools` | gateway → agent | request/reply | 工具列表 |
| `pa.rpc.agent.plugins` | gateway → agent | request/reply | Host 插件列表/启停/重载 |
| `pa.cmd.agent.run` | gateway → agent | request/reply + 流 | 启动一次 run，返回 ack |
| `pa.run.*.events` | agent → gateway | event | 流式事件；gateway 通配订阅后按 runId 分发 |
| `pa.agent.<agentId>.run.<runId>.cancel` | gateway → agent | request/reply | 取消指定 run |
| `pa.agent.<agentId>.run.<runId>.heartbeat` | gateway → agent | publish | 心跳，缺失即取消 |
| `pa.event.session.updated` | session → 任意 | publish | 可选：UI 实时刷新 |

队列组：

- `pa.rpc.session.*` 与 `pa.rpc.agent.*` 用 `queue=session-workers` / `agent-workers`，
  多个副本竞争消费；
- `pa.cmd.agent.run` 用 `queue=agent-runs`：一个 run 只会被一个 agent worker 接受，
  ack 返回该实例的 `agentId`；
- `pa.run.<runId>.events` **不用 queue group**：runId 唯一，只有发起它的 gateway
  实例订阅；多 gateway 时天然隔离，不依赖 Nginx 会话保持；
- 控制消息 `pa.agent.<agentId>.run...` 只路由到接受该 run 的 agent 实例。

## 5.3 信封

所有 NATS 负载使用统一信封：

```ts
interface Envelope<T> {
  id: string           // 消息 id（幂等/追踪）
  type: string         // 逻辑类型，如 'session.append'
  version: 1           // 内部契约版本
  at: number           // 毫秒时间戳
  traceId?: string     // 来自边缘的 X-Request-Id
  variant?: 'stable' | 'canary'
  payload: T
}
```

run 事件额外带 `runId` 与 `seq`：

```ts
interface RunEvent {
  runId: string
  seq: number             // 从 1 单调递增，gateway 用于去重/排序
  event: ChatEvent        // 复用 packages/sdk 的公共事件类型
}
```

## 5.4 Run 协议（时序）

```
gateway                    NATS                         agent-service
   │ subscribe pa.run.<id>.events
   │──── pa.cmd.agent.run ───────────────────────────────▶│
   │     {runId, sessionId, content, replySubject,        │
   │      heartbeat: true, variant}                       │
   │                         │  1. session.get + lease    │
   │                         │  2. reply ack {accepted, agentId}
   │◀── reply ack ───────────│                            │
   │                         │  3. append user message    │
   │                         │  4. llm.stream / tools     │
   │◀── pa.run.<id>.events ──│◀── publish {seq,event} ────│
   │  (session/delta/.../done|error)                      │
   │  unsubscribe + close SSE                             │
```

- Gateway **先订阅**事件 subject，再发 run 命令，避免首事件丢失；
- Agent 在 ack 前完成会话读取与租约获取，失败则 ack `{accepted:false, code}`，
  gateway 把错误映射为 SSE `error`（或 409/404）；
- 事件顺序由单个 agent 发布者保证；`seq` 兜底去重；
- 终态只有两种：`done` 或 `error`；gateway 收到终态后取消订阅并关闭 SSE。

## 5.5 租约、心跳、取消

- **租约**：`session.lease` 由 session-service 持有，key = sessionId，TTL 120s；
  run 开始时 acquire，运行中每 30s renew，结束/取消/异常时 release；
  acquire 冲突返回 `SESSION_BUSY`（HTTP 409）。
- **心跳**：gateway 每 10s 向 `pa.agent.<agentId>.run.<runId>.heartbeat` 发一次；
  agent 连续 30s 未收到则取消 run（网关崩溃/断网兜底）。
- **取消**：客户端断开 → gateway 立即发 `cancel`；agent abort 上游请求，
  已产生文本以 `aborted: true` 落盘，再发 `error(ABORTED)` 终态。
- **实例路由**：run ack 返回 `agentId`；后续心跳/取消只发给该实例，
  避免 queue group 把控制消息发给不持有 run 的副本。
- **Agent 崩溃**：租约 TTL 到期后同会话可重新运行；gateway 在首个事件 30s
  超时或事件中断 15s 后发 `error(STREAM_TIMEOUT)` 并关闭。

## 5.6 投递语义与背压

v1 使用核心 NATS（at-most-once）：

- token 级事件丢失可接受，最终消息已由 agent 写入 session-service；
- 客户端刷新后从 `GET /api/sessions/:id` 恢复一致状态；
- gateway 每个 run 的 pending 上限（如 1024 条）超限时主动取消并报
  `STREAM_OVERFLOW`，避免内存无界；
- 需要"绝不丢终态/审计"时再引入 JetStream（`pa.run.<id>.events` stream），
  不影响现有 subject 命名。

## 5.7 错误模型

内网错误统一为 `{ code, message, retryable }`：

| code | 来源 | gateway 映射 |
|---|---|---|
| `SESSION_NOT_FOUND` | session | 404 |
| `SESSION_BUSY` | session lease | 409 |
| `PRESET_NOT_FOUND` / `PLUGIN_NOT_FOUND` | agent | 404 |
| `LLM_NO_PROVIDER` / `LLM_AUTH` / `LLM_RATE_LIMIT` | agent | 502（SSE error） |
| `ABORTED` | agent | SSE error（499 语义） |
| `NATS_UNAVAILABLE` / `RPC_TIMEOUT` | gateway | 503 |
| `STREAM_TIMEOUT` / `STREAM_OVERFLOW` | gateway | SSE error |

## 5.8 NATS 部署与连接管理

- **开发**：单节点 `nats-server`，无持久化，重启丢 in-flight 消息（可接受）；
- **生产**：3 节点集群（`cluster` + `routes`），每服务独立账号，只授权所需 subject；
  监控端口 8222 仅内网；
- **连接**：每个服务进程一个连接，开启自动重连与指数退避；重连期间 RPC 快速失败
  （gateway 返回 503），不无限排队；
- **订阅管理**：gateway 每个 run 一个临时订阅，终态/取消/超时必须 `unsubscribe`；
  进程退出前 `drain()`，避免泄漏；
- **限制**：设置 `max_payload`、pending messages/bytes；网关对单 run pending 设上限
  （1024），超限取消并报 `STREAM_OVERFLOW`；
- **权限**：session 账号只允许 `pa.rpc.session.*`；agent 允许 run/lease/presets；
  gateway 允许 rpc + run 订阅；运维只读监控；
- **可观测**：连接数、重连次数、pending、慢消费者计数；NATS `/varz` 与 `/connz`
  只在监控网段开放。

## 5.9 容量规划与消费者治理

| 指标 | 估算 | 说明 |
|---|---|---|
| token 事件 | 20–100/秒/run | 取决于 provider 与分段 |
| 并发 run | 100 → 2k–10k msg/s | 核心 NATS 足够，agent 副本分摊 |
| RPC | 每次会话操作 1 次 | 延迟敏感，超时 3–5s |
| SSE 连接 | 单 gateway ~1k | 每连接 10–30LIB + Node 开销 |

背压策略：

- gateway 消费慢时，NATS 客户端 pending 增长；超过阈值直接取消 run 并关闭 SSE，
  不把压力反传成内存泄漏；
- agent 发布事件不加锁、不重试；失败只记录（会话日志是事实来源）；
- RPC 使用超时 + 有限重试（仅幂等读操作）；写操作靠 `eventId` 去重；
- 需要“绝不丢终态”时再引入 JetStream，subject 命名不变，仅增加持久订阅。

## 5.10 Subject 版本与兼容

- subject 名称属于 v1 契约；同一大版本内只做**新增** subject/字段；
- 破坏性变更新增 `pa.v2.*` 命名空间，服务按配置的 subject 前缀订阅，双发一段时间
  后切换；不原地改语义；
- 信封 `version` 标识内部契约版本，接收方不认识的版本直接拒绝（`RPC_VERSION`）；
- 禁止用通配符订阅跨域 subject（如 `pa.>`）做业务处理，避免权限与耦合失控。

## 5.11 账号、节点与调用 subject

| Subject | 方向 | 模式 | 说明 |
|---|---|---|---|
| `pa.rpc.account.auth` | gateway/relay → account | request/reply | 登录校验、token 刷新（内部） |
| `pa.rpc.account.pair` | gateway → account | request/reply | 设备配对码确认/吊销 |
| `pa.rpc.node.list` | gateway/agent → account | request/reply | 账号下的节点与在线状态 |
| `pa.rpc.node.get` | gateway/agent → account | request/reply | 单节点能力/ACL |
| `pa.rpc.node.register` | node-relay → account | request/reply | 节点上线/能力更新 |
| `pa.event.node.presence` | node-relay → 任意 | publish | 上线/下线事件 |
| `pa.node.<nodeId>.invoke` | gateway/agent/relay → node-relay | request/reply | 下发 Invocation |
| `pa.node.<nodeId>.events` | relay → 订阅方 | publish | 节点执行事件 |
| `pa.invoke.<invocationId>.events` | relay → gateway/agent | publish | 调用方消费的流式事件 |

约定：

- `accountId` 必须在信封与 subject 路由中校验；`nodeId` 全局唯一（按账号命名空间）；
- `pa.node.<nodeId>.invoke` 由 relay 消费并映射到对应 WSS 连接；无 queue group，
  避免被不持有连接的实例消费；
- 节点离线时 relay 返回 `NODE_OFFLINE`，不把消息留在 NATS；
- 跨账号/跨节点调用同样走账号 ACL；禁止直接订阅 `pa.node.>` 做业务；
- 详细调用协议与审批见 [账号、设备与跨端调用](../08-协同/19-账号设备与跨端调用.md) §19.5。
