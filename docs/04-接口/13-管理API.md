# 管理 API

> 上级：[接口文档索引](00-索引.md) · 设计：[中台服务与 RBAC](../03-设计文档/10-Admin/02-中台服务与RBAC设计.md) · [模型配额与日志](../03-设计文档/10-Admin/03-模型配额与日志设计.md)

## 1. 边界

- 前缀 `/api/admin`，管理端独立 SPA + `admin-service`；
- 鉴权：管理员 OIDC/账号，独立 audience/token；
- 用户 access token 调用返回 `403`；admin token 不能调用户端接口；
- 所有写操作强制审计；高风险二次确认（前端）；
- 敏感配置只返回掩码。

## 2. 登录与工作台

| 方法 | 路径 | 请求 | 响应 |
|---|---|---|---|
| POST | `/admin/auth` | `{code?, password?}` | `{adminToken,expiresIn}` |
| GET | `/admin/dashboard` | — | `{accounts,activeRuns,errorRate,costToday,alerts[]}` |

## 3. 账号与配置

| 方法 | 路径 | 请求 | 响应 |
|---|---|---|---|
| GET | `/admin/accounts` | `?cursor&status` | `{items,nextCursor}` |
| POST | `/admin/accounts` | `{email,role}` | `Account` |
| PATCH | `/admin/accounts/:id` | `{role?,status?}` | `Account` |
| PATCH | `/admin/config` | `{key,value}` | `{version}` |
| GET | `/admin/audit` | `?actor&action&from&to` | `{items}` |
| POST | `/admin/scim/sync` | — | `{jobId}` |

- 配置变更版本+1，可回滚；
- 审计只追加，导出带 checksum；
- SCIM 失败 `502 SCIM_FAILED`，保留上次数据。

## 4. 模型、配额与预算

| 方法 | 路径 | 请求 | 响应 |
|---|---|---|---|
| GET | `/admin/models` | `?provider` | `{items}` |
| POST | `/admin/models` | `{provider,model,key,capabilities,price}` | `Model` |
| PATCH | `/admin/models/:id` | `{price?,status?}` | `Model` |
| GET/PATCH | `/admin/quotas` | `{scope,rpm,tpm,dailyCost}` | `Quota` |
| GET/PATCH | `/admin/budgets` | `{scope,period,limit,action}` | `Budget` |

- 密钥只写不读，返回 `keyMasked`；
- Provider 不可达 `502 PROVIDER_UNREACHABLE`；
- 缺价标记 `unpriced`；
- 配额/预算超限动作：`alert` / `throttle` / `suspend`。

## 5. 日志与诊断

| 方法 | 路径 | 请求 | 响应 |
|---|---|---|---|
| GET | `/admin/logs` | `?service&level&from&to` | `{items}` |
| GET | `/admin/logs/export` | 同上 | 文件 + checksum |
| POST | `/admin/diagnostics` | `{from,to,components}` | `{jobId}` |
| GET | `/admin/diagnostics/:id` | — | 下载 |

日志不含密钥/正文；导出审计。

## 6. 插件、MCP、技能、Agent

| 方法 | 路径 | 请求 | 响应 |
|---|---|---|---|
| GET | `/admin/plugins` | — | `{items}` |
| POST | `/admin/plugins` | `{manifest,package}` | `Plugin` |
| POST | `/admin/plugins/:id/rollback` | `{version}` | `{ok:true}` |
| POST | `/admin/mcp-servers` | `{name,transport,url,source}` | `McpServer` |
| GET/POST | `/admin/skills` | `{name,prompt,tools}` | `Skill` |
| POST | `/admin/skills/:id/debug` | `{input}` | `{trace}` |
| POST | `/admin/skills/:id/publish` | — | `{version}` |
| POST | `/admin/skills/:id/rollback` | `{version}` | `{ok:true}` |
| GET/POST | `/admin/agents` | `{name,config}` | `Agent` |
| POST | `/admin/agents/:id/publish` | — | `{version}` |
| POST | `/admin/agents/:id/rollback` | `{version}` | `{ok:true}` |
| POST | `/admin/agents/:id/rollout` | `{scope,percent}` | `{ok:true}` |

- 签名失败 `403 SIGNATURE_INVALID`；版本不存在 `404 VERSION_MISSING`；
- 评估未过 `422 EVAL_FAILED`；工具/依赖缺失 `422 TOOL_MISSING`/`DEP_MISSING`；
- 灰度异常 `409 ROLLOUT_ABORTED`；回滚失败 `500 ROLLBACK_FAILED`。

## 7. 错误

统一格式见 [02-错误码设计](02-错误码设计.md)。

| code | alias | HTTP | 场景 |
|---|---|---:|---|
| `-10008` | `FORBIDDEN` | 403 | 非管理员/越权 |
| `91100101` | `INVALID_CONFIG` | 422 | 配置非法 |
| `91700201` | `SCIM_FAILED` | 502 | SCIM 同步失败 |
| `91700301` | `PROVIDER_UNREACHABLE` | 502 | Provider 不可达 |
| `90300301` | `SIGNATURE_INVALID` | 403 | 插件签名失败 |
| `90910401` | `VERSION_MISSING` | 404 | 版本不存在 |
| `90500402` | `VERSION_CONFLICT` | 409 | 版本冲突 |
| `91100601` | `TOOL_MISSING` | 422 | 依赖工具缺失 |
| `91100602` | `DEP_MISSING` | 422 | 依赖缺失 |
| `91500701` | `EVAL_FAILED` | 422 | 评估未过 |
| `91500801` | `ROLLOUT_ABORTED` | 409 | 灰度中止 |
| `91800901` | `ROLLBACK_FAILED` | 500 | 回滚失败 |
