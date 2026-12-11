# 6. Gateway 与公共接口

> 所属：[架构设计](../00-索引.md) · 状态：设计稿，尚未实现。

## 6.1 职责与原则

- 只做传输与编排：路由、zod 校验、SSE 写入、错误映射、请求 ID、健康检查；
- Nginx 已完成 TLS、粗粒度鉴权和身份注入；gateway 只校验透传身份与 scope，不重复登录流程；
- **身份头只信任边缘**：gateway 只接受来自边缘的身份头（边缘与 gateway 之间走内部 mTLS
  或共享 HMAC 签名），对直连/公网来源的 `X-Account-Id/X-Roles` 一律忽略或拒绝；
- 每个请求生成 `traceId`（优先复用边缘 `X-Request-Id`），写入 NATS 信封；
- 不落盘、不持有跨请求状态；可横向扩多个副本，Nginx 轮询即可；
- 公共 HTTP/SSE 契约以 [接口文档索引](../../04-接口/00-索引.md) 为准，本册只描述实现职责。

## 6.2 路由映射

| 方法 / 路径 | 下游 | 说明 |
|---|---|---|
| `GET /api/client-config` | 静态文件 | wireVersion、minVersions、features、插件 manifest |
| `GET /api/health` | 自身 + ping | 聚合 gateway/NATS/下游就绪状态 |
| `GET /api/models` | `agent.models` | provider/模型列表 |
| `GET /api/tools` | `agent.tools` | 已注册工具 |
| `GET /api/presets` | `agent.presets` | 预设列表 |
| `POST /api/presets/reload` | `agent.presets` | 重载预设 |
| `GET /api/sessions` | `session.list` | 摘要列表 |
| `POST /api/sessions` | `session.create` | 创建会话 |
| `GET /api/sessions/:id` | `session.get` | 消息重放 |
| `PATCH /api/sessions/:id` | `session.update` | 标题/预设 |
| `DELETE /api/sessions/:id` | `session.delete` | 删除 |
| `POST /api/sessions/:id/messages` | `agent.run` | SSE 流 |
| `GET /api/plugins` | `agent.plugins` | Host 插件状态 |
| `POST /api/plugins/:id/enable\|disable\|reload` | `agent.plugins` | 启停/重载 |

所有写请求在 gateway 完成 zod 校验；下游只接受已校验的结构，避免重复校验逻辑。

## 6.3 SSE 生命周期

1. 读取会话（`session.get`）：不存在 → 404，**不写 SSE 头**；
2. 生成 `runId`，先订阅 `pa.run.<runId>.events`（避免首事件丢失）；
3. 发 `pa.cmd.agent.run`，等待 ack（超时 5s → 503）；`accepted:false` 按错误码
   返回 HTTP 404/409/502，不进入 SSE；
4. ack 成功后才写响应头：

```
content-type: text/event-stream; charset=utf-8
cache-control: no-cache, no-transform
connection: keep-alive
x-accel-buffering: no
```

5. 逐条转发 `RunEvent`，SSE 事件名/数据与公共契约完全一致；
6. `req.on('close')` → 发 `cancel`；终态/取消后取消订阅；
7. 15s 注释心跳；首事件 30s、空闲 60s 超时后发 `error(STREAM_TIMEOUT)` 并关闭；
8. 每个 run 的 NATS pending 上限 1024，超限取消并报 `STREAM_OVERFLOW`。

## 6.4 错误映射

| 下游 code | HTTP / SSE | 备注 |
|---|---|---|
| `SESSION_NOT_FOUND` | 404 | 进入 SSE 前 |
| `SESSION_BUSY` | 409 | 进入 SSE 前（run ack 拒绝） |
| `PRESET_NOT_FOUND` / `PLUGIN_NOT_FOUND` | 404 | 进入 SSE 前 |
| `LLM_NO_PROVIDER` / `LLM_AUTH` / `LLM_RATE_LIMIT` | SSE `error` | 502 语义，流内返回 |
| `ABORTED` | SSE `error` | 客户端断开/取消 |
| `NATS_UNAVAILABLE` / `RPC_TIMEOUT` | 503 | 未进入 SSE |
| `STREAM_TIMEOUT` / `STREAM_OVERFLOW` | SSE `error` | gateway 自身判定 |

进入 SSE 后不再改变 HTTP 状态；所有错误以 `error` 事件收尾，客户端据此提示/重试。

## 6.5 就绪与健康

- `/healthz`：进程存活，不依赖下游；
- `/readyz`：NATS 已连接 + 至少一个 session/agent worker 可用（发轻量 request）；
- 边缘被动健康检查使用 `/readyz`，失败时从 gateway 池摘除；
- 启动顺序：NATS → session → agent → gateway → edge；gateway 启动时允许下游暂不可用，
  但 `/readyz` 必须为 false。

## 6.6 client-config 与版本门禁

`GET /api/client-config` 返回同一份 `client-config.json`：

```json
{
  "wireVersion": 1,
  "minVersions": { "web": "1.0.0", "desktop": "1.0.0", "android": "0.1.0" },
  "features": { "webPlugins": true, "fileUpload": true },
  "webPluginsManifest": "/web-plugins.json"
}
```

- 边缘加载同一文件到 Lua 共享字典，按 `X-PA-Client-Version` 做 426 门禁（§7.14）；
- gateway 原样返回，不自行拼接版本；
- 修改该文件即可调整最低版本/特性，无需重编译客户端。

## 6.7 账号、节点与调用路由

| 方法 / 路径 | 下游 | 说明 |
|---|---|---|
| `POST /api/auth/session` | account-service | 用 OIDC token 换账号会话（或校验并转发） |
| `GET /api/nodes` | account-service | 当前账号的节点列表、在线状态、能力 |
| `GET /api/nodes/:id` | account-service | 单节点详情/ACL |
| `POST /api/devices/pair` | account-service | 确认桌面配对码 |
| `DELETE /api/devices/:id` | account-service | 吊销设备/节点 |
| `POST /api/invocations` | relay → node/cloud | 发起调用；`stream=true` 返回 SSE |
| `GET /api/invocations/:id` | account-service | 调用审计/结果 |

- 所有 `/api/*`（除登录回调与 client-config）要求账号 access token；gateway 校验后
  把 `accountId` 写入请求上下文与 NATS 信封，下游再次校验；
- `POST /api/invocations` 与聊天类似：先鉴权/ACL，拿到 `invocationId` 后订阅
  `pa.invoke.<id>.events`，再下发 `pa.node.<nodeId>.invoke`；节点离线返回 409；
- 高权限 capability（`shell.exec` 等）在 SSE 中产生 `approval.required` 事件，
  等待 Web/Mobile/桌面审批后继续；
- gateway 不保存调用状态，审计由 account-service 落库；
- 详细协议见 [账号、设备与跨端调用](../08-协同/19-账号设备与跨端调用.md) §19.5。

## 6.8 中台管理入口

中台管理不经过用户 gateway，由边缘直接路由到独立服务：

| 路径 | 下游 | 说明 |
|---|---|---|
| `/admin`、`/admin/*` | `admin-web` 静态资源 | 独立管理 SPA |
| `/api/admin/*` | `admin-service` | 独立 admin token + RBAC |
| `/api/library/*` | `library-service` | 资料库运行时 API，按账号/LIB ACL |

- admin-service 使用独立鉴权与审计，不接受用户 access token；
- 用户 `/api/*` 与 `/api/admin/*` 在网络策略、限流、日志上分离；
- admin-service 只在内网暴露，边缘做 IP/管理面限制。

## 6.9 项目 API

| 方法 / 路径 | 下游 | 说明 |
|---|---|---|
| `GET/POST /api/projects` | project-service | 项目列表/创建 |
| `GET/PATCH/DELETE /api/projects/:id` | project-service | 详情/设置/归档 |
| `GET/POST /api/projects/:id/sessions` | project-service → session | 项目会话 |
| `POST/DELETE /api/projects/:id/libraries` | project-service → library | 绑定资料库 |
| `GET/POST/PATCH/DELETE /api/projects/:id/members` | project-service → account | 成员/角色 |

- 所有项目接口校验 `projectId + accountId`，非成员返回 404；
- 项目绑定只写关系，不复制会话/资料库/Agent；
- 归档项目只读，删除为软删并写审计。

## 6.10 文件 API

| 方法 / 路径 | 下游 | 说明 |
|---|---|---|
| `GET/POST /api/files` | file-service | 列表/上传 |
| `GET/DELETE /api/files/:id` | file-service | 元数据/删除 |
| `GET /api/files/:id/preview` | file-service | 图片/PDF/Office/代码等预览 |
| `POST /api/files/:id/upload-session` | file-service | 分片/断点续传 |

- 上传后做 MIME 检测与病毒扫描；预览在沙箱/只读环境渲染；
- 签名 URL 短期有效，跨账号 404；
- Office/PDF 转换走异步任务并缓存。
