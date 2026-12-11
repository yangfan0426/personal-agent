# Manager

> 上级：[接口文档索引](00-索引.md) · 设计：[作用域与权限](../03-设计文档/04-Manager/01-作用域与权限设计.md) · [操作与审批](../03-设计文档/04-Manager/04-操作与审批设计.md)

## 1. 权限模型

Manager 权限 = 用户 ACL ∩ `ScopeGrant` ∩ 项目 ACL：

- 默认只读；
- 跨项目写需要显式 `ScopeGrant`；
- 写操作必须 preview → approval → apply；
- 越权/跨项目统一 404。

## 2. 作用域授权

| 方法 | 路径 | 请求 | 响应 |
|---|---|---|---|
| GET | `/manager/scope-grants` | `?projectId` | `{items}` |
| POST | `/manager/scope-grants` | `{projectId, capabilities, expiresAt}` | `Grant` |
| DELETE | `/manager/scope-grants/:id` | — | `{ok:true}` |

`capabilities` 示例：`read`、`summarize`、`task.write`、`action.apply`；授权变更审计。

## 3. 检索与摘要

| 方法 | 路径 | 请求 | 响应 |
|---|---|---|---|
| POST | `/manager/search` | `{query, projectIds?, types?}` | `{results}` |
| POST | `/manager/summarize` | `{sessionIds?, projectIds?, period}` | `{digestId,status}` |
| GET | `/manager/digest` | `?period&projectId` | `Digest` |
| GET | `/manager/inbox` | `?cursor&unread` | `{items,nextCursor}` |

检索结果只含授权范围；摘要未就绪 `409 NOT_READY`；超时 `504 RETRIEVAL_TIMEOUT`。

## 4. 任务

| 方法 | 路径 | 请求 | 响应 |
|---|---|---|---|
| POST | `/manager/tasks` | `{title, projectId?, dueAt?, sourceSessionId?}` | `Task` |
| PATCH | `/manager/tasks/:id` | `{status?, dueAt?, ownerId?}` | `Task` |
| POST | `/manager/tasks/extract` | `{sessionId}` | `{candidates[]}` |

- `dueAt` 非法 `400 INVALID_ARGUMENT`；
- 只能改自己可见项目的任务；
- 提取候选需确认后才创建。

## 5. 跨项目操作

| 方法 | 路径 | 请求 | 响应 |
|---|---|---|---|
| POST | `/manager/actions/preview` | `{action,target,params}` | `{previewId,impact}` |
| POST | `/manager/actions/apply` | `{previewId}` | `{operationId,result}` |
| POST | `/manager/actions/:id/undo` | — | `{result}` |

流程：

```mermaid
flowchart LR
    A["preview"] --> B["影响摘要"]
    B --> C{"审批?"}
    C -->|"批准"| D["apply"]
    C -->|"拒绝"| E["终止"]
    D --> F["undo 窗口"]
```

- preview 过期 `410 PREVIEW_EXPIRED`；
- 审批拒绝 `403 APPROVAL_DENIED`；
- undo 超窗口 `410 UNDO_EXPIRED`；
- 操作写审计，记录 before/after 摘要。

## 6. 委派与审批

| 方法 | 路径 | 请求 | 响应 |
|---|---|---|---|
| POST | `/manager/delegate` | `{taskId, projectId, agentId}` | `{delegationId}` |
| POST | `/manager/delegate/:id/cancel` | — | `{ok:true}` |
| GET | `/manager/approvals` | `?status` | `{items}` |
| POST | `/manager/approvals/:id` | `{decision, reason?}` | `{ok:true}` |

- 委派只允许到授权项目/Agent；
- 审批含参数摘要与影响，批准后一次性有效；
- 审批/委派均审计。

## 7. 错误

统一格式见 [02-错误码设计](02-错误码设计.md)。

| code | alias | HTTP | 场景 |
|---|---|---:|---|
| `40300601` | `SCOPE_ESCALATION` | 403 | 权限放大 |
| `40940101` | `PREVIEW_EXPIRED` | 410 | 预览过期 |
| `40940201` | `UNDO_EXPIRED` | 410 | 撤销过期 |
| `40500301` | `SUMMARY_NOT_READY` | 409 | 摘要未就绪 |
| `40700401` | `SUMMARY_FAILED` | 502 | 摘要失败 |
| `40700501` | `DELEGATION_FAILED` | 502 | 委派失败 |
| `-10008` | `FORBIDDEN` | 403 | 权限不足 |
