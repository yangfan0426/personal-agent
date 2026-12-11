# NATS 契约

> 上级：[接口文档索引](00-索引.md) · 设计：[微服务与 NATS](../03-设计文档/14-Network/02-微服务与NATS设计.md)

## 1. 两种语义

| 语义 | API | 消费方式 |
|---|---|---|
| 命令 | `send`（request/reply） | queue group，每服务一组，只消费一次 |
| 事件 | `emit`（pub/sub） | 广播，所有订阅者都收到 |

命令不持久化；事件至少一次，消费端幂等。

## 2. Subject

| Subject | 方向 | 说明 |
|---|---|---|
| `pa.cmd.<service>.<action>` | gateway/service → service | 命令，有 reply |
| `pa.run.<runId>.events` | agent → 所有 gateway | run 事件，**不设 queue group** |
| `pa.event.<domain>.<type>` | service → 订阅方 | 领域事件 |
| `notification.request` | 任意 → 通知中心 | 通知请求 |

命名：

- `<service>`：`session`、`agent`、`account`、`project`、`file`、`library`、`admin`；
- `<action>`：动词，如 `create`、`cancel`、`append`；
- `runId` 为 UUID，不拼用户输入。

## 3. 信封

```json
{
  "eventId": "evt_01J...",
  "type": "run.state",
  "version": 1,
  "occurredAt": "2026-12-11T03:00:00Z",
  "traceId": "4bf92f...",
  "accountId": "…",
  "payload": { "runId": "…", "state": "running" }
}
```

| 字段 | 必填 | 说明 |
|---|---|---|
| `eventId` | 是 | 幂等键，UUID/ULID |
| `type` | 是 | `<domain>.<event>` |
| `version` | 是 | schema 版本，从 1 开始 |
| `occurredAt` | 是 | RFC3339 UTC |
| `traceId` | 是 | 跨服务追踪 |
| `accountId` | 是 | 租户上下文 |
| `payload` | 是 | 事件体，按 type 定义 |

## 4. 命令

```ts
// gateway
const res = await client.send('pa.cmd.session.append', payload).toPromise();
```

```ts
// service
@MessagePattern('pa.cmd.session.append')
async append(payload) { ... }
```

规则：

- 命令幂等键放 payload（`idempotencyKey`），服务端去重；
- 超时默认 5s，重试上限 2 次，非幂等命令不自动重试；
- 无 responder → `NO_RESPONDER`；超时 → `TIMEOUT`；
- 错误用 `{ok:false, code, message}` 返回，不抛裸异常。

## 5. 事件

```ts
await client.emit('pa.run.123.events', envelope);
```

- `pa.run.*.events` 广播到所有 gateway；gateway 只处理本机有连接的 run；
- 事件 `seq` 在 run 内递增，gateway 按 `seq` 去重/排序；
- 事件至少一次；重复由 `eventId`/`seq` 去重；
- 事件不持久化为业务事实，事实在 PG/S3；
- 关键事件（消息、工具调用）先落 JSONL/PG，再发事件。

## 6. 典型事件

| type | payload |
|---|---|
| `run.state` | `{runId,state}` |
| `run.delta` | `{runId,seq,text}` |
| `run.tool_call` | `{runId,seq,callId,name,args}` |
| `run.tool_result` | `{runId,seq,callId,ok,output}` |
| `run.done` | `{runId,messageId,finishReason}` |
| `run.error` | `{runId,code,message}` |
| `session.appended` | `{sessionId,eventId,seq}` |
| `usage.recorded` | `{runId,model,tokens,cost}` |
| `node.offline` | `{nodeId,lastSeenAt}` |

## 7. 断连与重试

- 客户端自动重连并恢复订阅；
- 重连后 `pa.run.*.events` 可能漏事件，gateway 从 PG/JSONL 补发；
- 队列积压告警 `QUEUE_LAG`，扩容消费者；
- 事件消费失败进死信/重试队列，超过阈值告警。

## 8. 权限

- NATS account 按服务隔离；
- 只允许发布/订阅白名单 subject；
- 越权 subject 拒绝并告警；
- 生产禁用匿名连接。

## 9. 错误

| code | 含义 | 处理 |
|---|---|---|
| `NO_RESPONDER` | 无订阅者 | 503，重试/降级 |
| `TIMEOUT` | 命令超时 | 504，按幂等重试 |
| `NATS_DISCONNECTED` | 断连 | 重连后重试 |
| `QUEUE_LAG` | 积压 | 扩容/告警 |
