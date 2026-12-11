# 会话与 SSE

> 上级：[接口文档索引](00-索引.md) · 错误：[02-错误码设计](02-错误码设计.md) · 设计：[消息与 SSE](../03-设计文档/02-Chat/01-消息与SSE设计.md)

## 1. 模型

```
Session 1─N Message/Event
Session 1─N Branch
Session 1─1 Lease（单写者）
Run 1─N Event（seq 递增）
```

- 正文在 JSONL，索引在 PG；
- 会话删除为软删，历史保留；
- 同一会话同时只允许一个 run（租约）；
- 事件按 `runId:seq` 排序，可重放。

## 2. 会话

| 方法 | 路径 | 请求 | 响应 |
|---|---|---|---|
| GET | `/sessions` | `?cursor&limit&projectId&archived` | `{items,nextCursor}` |
| POST | `/sessions` | `{title?, projectId?, presetId?, agentId?, modelId?}` | `SessionSummary`（201） |
| GET | `/sessions/:id` | `?messagesLimit` | `SessionDetail` |
| PATCH | `/sessions/:id` | `{title?, presetId?, agentId?, modelId?}` | `SessionSummary` |
| DELETE | `/sessions/:id` | — | `{ok:true}` |

```json
// SessionSummary
{
  "id": "…",
  "title": "新会话",
  "projectId": null,
  "presetId": null,
  "agentId": null,
  "modelId": "…",
  "messageCount": 12,
  "updatedAt": "2026-12-11T03:00:00Z"
}
```

`SessionDetail` 追加：

```json
{
  "messages": [ { "id": "…", "role": "user", "content": "…", "createdAt": "…" } ],
  "headEventId": "evt_…",
  "branches": [ { "id": "…", "headEventId": "…" } ]
}
```

- 跨账号统一 404；
- 会话运行中修改模型/Agent 返回 `409 SESSION_RUNNING`（只影响下一条消息的配置需等 run 结束）。

## 3. 发送消息

`POST /api/sessions/:id/messages`

```json
{
  "content": "帮我看下这个报错",
  "attachments": ["file_…"],
  "idempotencyKey": "…"
}
```

```json
{ "runId": "run_…", "seq": 1 }
```

失败：

| 场景 | code | alias | HTTP |
|---|---|---:|---:|
| 会话不存在/跨账号 | `20400101` | `SESSION_NOT_FOUND` | 404 |
| 已有运行 | `20500101` | `SESSION_BUSY` | 409 |
| 内容为空/超长 | `-10001` | `INVALID_ARGUMENT` | 400 |
| 模型配额/预算 | `-10012` / `93600101` | `QUOTA_EXCEEDED` / `BUDGET_EXCEEDED` | 429 |

语义：

- 先 append 用户消息（eventId 去重），再申请租约；
- 失败不产生半条消息；
- 返回 `runId` 后客户端订阅事件流。

## 4. 订阅事件（SSE）

`GET /api/runs/:runId/events`

请求头可选：`Last-Event-ID: <runId>:<seq>`。

响应头：

```
content-type: text/event-stream; charset=utf-8
cache-control: no-cache, no-transform
connection: keep-alive
x-accel-buffering: no
```

事件：

| event | data |
|---|---|
| `state` | `{ "state": "queued\|running\|waiting_approval\|cancelled" }` |
| `delta` | `{ "text": "..." }` |
| `tool-call` | `{ "id","name","args" }` |
| `tool-result` | `{ "id","name","ok","output","durationMs" }` |
| `done` | `{ "messageId","finishReason":"stop\|tool_calls\|max_steps\|cancelled" }` |
| `error` | `{ "code","msg" }` |

示例：

```
id: run_123:1
event: state
data: {"state":"running"}

id: run_123:2
event: tool-call
data: {"id":"call_1","name":"calculator","args":{"expression":"(2+3)*4"}}

id: run_123:3
event: tool-result
data: {"id":"call_1","name":"calculator","ok":true,"output":"20","durationMs":0}

id: run_123:4
event: delta
data: {"text":"计算结果是 20"}

id: run_123:5
event: done
data: {"messageId":"…","finishReason":"stop"}
```

规则：

- 同一 run 内 `seq` 从 1 递增；客户端按 `seq` 去重；
- `tool-call` 一定先于对应 `tool-result`；
- `done`/`error` 为终态，服务端随后关闭；
- 15s 心跳 `: ping`；60s 无事件判超时；
- 客户端断开 => 取消 run；重连带 `Last-Event-ID`；
- 缺口返回 `409 REPLAY_GAP`，客户端重新 `GET /sessions/:id`。

## 5. 取消

`POST /api/runs/:runId/cancel`

→ `{ "ok": true }`

- 已结束：`409 RUN_TERMINAL`；
- 取消会清理沙箱/工具进程；
- 已生成文本以 `aborted` 落盘。

## 6. 回退、分支与检查点

| 方法 | 路径 | 请求 | 响应 |
|---|---|---|---|
| POST | `/sessions/:id/rewind` | `{messageId, scope:"chat"\|"workspace"\|"both"}` | `{branchId, headEventId}` |
| GET | `/sessions/:id/branches` | — | `{items}` |
| POST | `/branches/:id/switch` | — | `{ok:true}` |
| POST | `/checkpoints/:id/restore` | `{scope}` | `{restored, skipped[]}` |

规则：

- 运行中回退 `409 SESSION_RUNNING`；
- 回退不删除历史，只新建分支；
- workspace 回退需要快照，缺失 `409 SNAPSHOT_MISSING`；
- 检查点损坏 `409 CHECKPOINT_CORRUPT`。

## 7. 组织、分享、导入导出

| 方法 | 路径 | 请求 | 响应 |
|---|---|---|---|
| PATCH | `/sessions/bulk` | `{ids, tags?, archived?}` | `{updated, failed[]}` |
| POST | `/sessions/:id/share` | `{expiresIn?}` | `{token, url, expiresAt}` |
| POST | `/export` | `{sessionIds, format:"json"\|"markdown"}` | `{jobId}` |
| GET | `/export/:jobId` | — | `{status, url?, checksum?}` |
| POST | `/import` | 包（multipart/JSON） | `{sessionIds}` |
| PATCH | `/messages/:id` | `{content?, feedback?}` | `Message` |
| DELETE | `/messages/:id` | — | `{ok:true}` |

- 分享 token 只读，过期/撤销 `410 SHARE_EXPIRED`；
- 导出异步，完成后给签名 URL + checksum；
- 批量部分失败返回 `200` + `failed[]`（或 `PARTIAL_FAILED`）；
- 已生成后续消息的 message 不可改：`409 MESSAGE_LOCKED`。

## 8. 错误

统一格式见 [02-错误码设计](02-错误码设计.md)；下表 `code` 为业务码，`alias` 供日志/文档使用。

| code | alias | HTTP | 场景 |
|---|---|---:|---|
| `20400101` | `SESSION_NOT_FOUND` | 404 | 会话不存在/跨账号 |
| `20500101` | `SESSION_BUSY` | 409 | 已有运行 |
| `20500102` | `SESSION_RUNNING` | 409 | 运行中禁止修改/回退 |
| `20500201` | `MESSAGE_LOCKED` | 409 | 消息已生成后续内容 |
| `20500301` | `REPLAY_GAP` | 409 | 事件缺口 |
| `20500601` | `CHECKPOINT_CORRUPT` | 409 | 检查点损坏 |
| `20400602` | `BRANCH_NOT_FOUND` | 404 | 分支不存在 |
| `20500603` | `SNAPSHOT_MISSING` | 409 | 工作区快照缺失 |
| `20600501` | `EXPORT_TOO_LARGE` | 413 | 导出超限 |
| `20940401` | `SHARE_EXPIRED` | 410 | 分享过期/撤销 |
| `20910601` | `INVALID_FORMAT` | 422 | 导入格式错误 |
| `20950701` | `PARTIAL_FAILED` | 200 | 批量部分失败 |
| `-10001` | `INVALID_ARGUMENT` | 400 | 内容为空/超长 |

## 9. 追溯

| 需求 | 设计 |
|---|---|
| 消息/SSE | [消息与 SSE](../03-设计文档/02-Chat/01-消息与SSE设计.md) |
| 回退/分支 | [回退与分支](../03-设计文档/02-Chat/03-回退与分支设计.md) |
| 组织/导出 | [组织与导出](../03-设计文档/02-Chat/04-组织与导出设计.md) |
| 日志/租约 | [会话日志与租约](../03-设计文档/02-Chat/05-会话日志与租约设计.md) |
