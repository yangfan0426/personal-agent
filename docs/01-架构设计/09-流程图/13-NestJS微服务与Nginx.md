# 13. NestJS 微服务与 Nginx 分层

> 所属：[流程图索引](00-索引.md) · 模块：NestJS / Nginx · 配套：[5. NATS 消息层](../02-服务端/05-NATS消息层.md)、[7. 边缘层 Nginx](../03-网络/07-边缘层Nginx.md)。

```mermaid
flowchart TB
    C["Web / Android / Desktop"] -->|"HTTPS / SSE"| NGX["Nginx：TLS / 路由 / 限流 / 鉴权 / 上游"]

    NGX -->|"已鉴权请求"| GW["gateway：Nest HTTP + ClientProxy"]
    NGX -.->|"auth_request"| AC["account-service"]

    GW -->|"send / emit"| NATS[("NATS")]
    NATS --> AG["agent-service：Nest 微服务"]
    NATS --> SS["session-service：Nest 微服务"]
    NATS --> AC
    NATS --> PS["project / file / admin-service：Nest 微服务"]

    AG --> PG[("PostgreSQL 17")]
    SS --> PG
    AC --> PG
    PS --> PG
    AG --> VK[("Valkey 8")]
    SS --> OBJ[("S3 / Ceph RGW")]
```

## 分层规则

- **Nginx**：TLS、静态、路由、限流、鉴权、上游权重/健康；**不写业务、不查业务库**；
- **NestJS**：gateway 是 HTTP 入口 + `ClientProxy`；其余业务服务是
  `@nestjs/microservices` + `Transport.NATS`；
- **鉴权**：Nginx 校验 token/签名/过期并注入身份头；gateway/服务再校验 scope；
- **per-run 事件**：gateway 用 `@EventPattern('pa.run.*.events')` 订阅一次，按 runId
  分发到本机 SSE；
- **负载**：HTTP 上游权重在 Nginx；NATS 同组竞争消费用 Nest `queue`；
- 两者是不同层，**一起使用不冲突**。

## 相关文档

- [5. NATS 消息层](../02-服务端/05-NATS消息层.md)
- [6. Gateway 与公共接口](../02-服务端/06-Gateway与公共接口.md)
- [7. 边缘层 Nginx](../03-网络/07-边缘层Nginx.md)
- [11. Nginx 路由](11-Nginx路由.md)
