# 11. Nginx 路由：流量、鉴权、上游

> 所属：[流程图索引](00-索引.md) · 模块：Nginx / 上游 · 配套图与文档见文末。

```mermaid
flowchart TB
    CLIENT["浏览器 / 移动端 / 桌面"] -->|"HTTPS :443"| NGX["Nginx / OpenResty"]
    NGX --> TLS["TLS / HTTP2 / 限流"]
    TLS --> ROUTE{"location 路由"}

    ROUTE -->|"/assets /web-plugins"| STATIC["静态资源 / 长缓存"]
    ROUTE -->|"/"| SPA["SPA fallback → index.html"]
    ROUTE -->|"/api/sessions/*/messages"| SSE["SSE location：buffering off"]
    ROUTE -->|"/api/*"| AUTH["auth_request / JWT"]
    ROUTE -->|"/admin"| ADMINW["admin-web 静态"]
    ROUTE -->|"/api/admin/*"| ADMINS["admin-service"]
    ROUTE -->|"/__pa/*"| MGMT["本机管理面：127.0.0.1 + token"]
    ROUTE -->|"/healthz"| HEALTH["边缘健康检查"]

    SSE --> AUTH
    AUTH -->|"通过"| GW["gateway upstream"]
    AUTH -->|"拒绝"| DENY["401 / 403"]
    AUTH --> AC["account-service / JWT"]

    GW --> SPLIT{"map / upstream 权重"}
    SPLIT -->|"stable"| G1["gateway-stable"]
    SPLIT -->|"canary"| G2["gateway-canary"]
    UP["upstream 健康 / 权重"] --> SPLIT

    D["Desktop 节点"] -->|"WSS 出站"| RELAY["node-relay"]
```

关键配置：

| 项 | 值 / 说明 |
|---|---|
| 鉴权 | `auth_request` 到 account-service 或 JWT 校验；注入 `X-Account-Id`/`X-Roles`，剥离客户端伪造头；服务再校验 scope |
| SSE | `proxy_http_version 1.1`、`Connection ""`、`proxy_buffering off`、`proxy_cache off`、`gzip off`、`X-Accel-Buffering no`、长 `proxy_read_timeout` |
| 静态 | 带 hash 资源长缓存；`index.html`/manifest 不缓存 |
| 管理面 | `/__pa/*` 仅 `127.0.0.1` + token；公网 deny |
| 分流 | `upstream` 权重 + `map`/header；Lua 仅辅助鉴权/SSE；显式 header 优先 |
| 上游 | peers/健康检查；失败摘除、重试；权重变更走管理面 |
| 限流 | API 与 SSE 分别 `limit_req`/`limit_conn`，超限 429/503 |
| 超时 | SSE 读超时需大于最长 run；普通 API 3–5s |
| 禁止 | 不代理 NATS subject、不做 L4 NATS 转发；Desktop WSS 直连 relay |

> 边缘只做 HTTP 流量、鉴权、上游数据；业务与 NATS 负载在 Nest 微服务。
> 配置与 Lua 详见 [7. 边缘层 Nginx](../03-网络/07-边缘层Nginx.md)。
## 相关文档

- [7. 边缘层 Nginx](../03-网络/07-边缘层Nginx.md)
- [4. 服务边界与数据](../02-服务端/04-服务边界与数据.md)
