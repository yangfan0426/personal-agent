# Nginx 流量与鉴权设计

> 状态：设计稿 · 负责人：边缘组 · 关联需求：EDGE-001、EDGE-002、EDGE-005、EDGE-009、EDGE-011
> 上级：[总体设计](../01-总体设计.md) · 发布：[03-发布与故障切换设计](03-发布与故障切换设计.md) · 鉴权：[08-Account/01-登录与OIDC](../08-Account/01-登录与OIDC设计.md)

## 1. 背景、目标与非目标

### 1.1 背景与问题

公网流量需要 TLS、静态资源、SSE、限流与身份校验。如果都交给应用服务：

- 静态资源占用应用连接；
- SSE 容易被代理缓冲；
- 无效 token 直达业务；
- 无法统一限流。

**不做的后果**：首屏慢、SSE 假死、攻击直达业务、无法止损。

### 1.2 目标与非目标

目标：

- 静态/SPA 回退正确，`/api` 不被误回退；
- SSE 不缓冲/不压缩，逐事件到达；
- 边缘校验 token 并注入身份头，剥离伪造头；
- 按 IP/账号限流，维护模式可降级；
- 插件包可分发/回滚。

非目标：

- 不实现灰度/证书/健康（见 03）；
- 不实现业务鉴权（scope 在服务）；
- 不做 WAF（v1 基础规则）。

### 1.3 约束与假设

- 边缘是唯一公网入口；
- 只信任边缘注入的身份头；
- SSE 用 HTTP/1.1，关闭 buffering；
- 静态 hash 长缓存，index 短缓存；
- 无效 token 401，不转发。

## 2. 上下文与边界

| 外部系统/角色 | 关系 | 接口/协议 | 信任边界 |
|---|---|---|---|
| 客户端 | HTTPS/SSE | 公网 | 已鉴权 |
| gateway | 上游 | HTTP | 内部 |
| account-service | auth_request | 内部 | 内部 |
| 对象存储/CDN | 静态/插件包 | 内部 | 内部 |

- 系统边界：本文负责静态/SSE/限流/边缘鉴权；不负责业务权限；
- 数据边界：边缘不存业务数据；
- 信任边界：客户端头不可信；身份由边缘注入。

## 3. 方案决策

| 方案 | 核心思路 | 代价/风险 | 结论 |
|---|---|---|---|
| A 静态走应用 | 简单 | 占资源/无缓存 | 不采用 |
| B 边缘托管 + SPA 回退（采用） | 快、可缓存 | 需精确 location | **采用** |
| C 鉴权放 gateway | 简单 | 攻击直达业务 | 不采用 |

- 选择理由：静态/SSE/鉴权是边缘职责；
- 为什么不是 A：首屏与成本；
- 为什么不是 C：无效流量进入业务；
- 新增问题与缓解：
  - 代理缓冲 → 关闭 buffering；
  - 伪造头 → 剥离；
  - 限流误伤 → 分 IP/账号阈值。
- 验证指标：首字节、SSE 逐事件、伪造头 0、无效 token 0 转发。

## 4. 总体方案

### 4.1 文字说明

**组成**：`RouteTable`（location）、`Static`（静态/回退）、`SseProxy`（流）、`Auth`（token/头）、`Limit`（限流）。

**主路径**：请求到边缘 → 按 location 分流：静态直接返回、`/api` 先鉴权 → 注入身份头 → 转发 gateway；SSE location 关闭缓冲。

**边界与失败点**：边缘不查业务库；只做 token 校验/身份注入。失败点：静态缺失（回退/404）、SSE 上游断开（关闭）、限流（429）、鉴权服务不可用（拒绝）。

### 4.2 架构图

```mermaid
flowchart TB
    C["客户端"] --> N["Nginx"]
    N --> S["静态/SPA"]
    N --> A["auth_request"]
    A --> AC["account-service"]
    N --> G["gateway"]
    N --> SSE["SSE location"]
```

图后说明：

- `/api` 不参与 SPA 回退；
- SSE 独立 location，关闭 buffering/gzip；
- 鉴权失败 401 不转发；
- 身份头只由边缘注入。

### 4.3 组件职责

| 组件 | 职责 | 输入/输出 | 不负责 |
|---|---|---|---|
| RouteTable | location 分流 | 路径 → 上游 | 业务 |
| Static | 静态/回退 | 文件 → 响应 | 鉴权 |
| SseProxy | 流式转发 | 事件 → 客户端 | 生成 |
| Auth | token/头 | 请求 → 身份 | scope |
| Limit | 限流/维护 | 请求 → 429/503 | 业务 |

## 5. 关键流程

### 5.1 静态与 SPA

**触发**：浏览器访问页面/资源。
**参与方**：RouteTable、Static。
**步骤**：

1. `/assets`/插件包命中 → 长缓存；
2. `index.html` 短缓存；
3. 非 `/api` 未命中 → `try_files` 回 `index.html`；
4. `/api` 404 保持 404；
5. 路径穿越拒绝。

**分支**：静态缺文件回退；`/assets` 404。
**终态**：页面可刷新，API 404 不被 HTML 覆盖。

```mermaid
flowchart LR
    A["请求"] --> B{"路径"}
    B -->|"静态"| C["直接返回"]
    B -->|"/api"| D["鉴权/转发"]
    B -->|"其他"| E["回退 index"]
```

### 5.2 SSE

**触发**：聊天建立 SSE。
**参与方**：SseProxy、gateway。
**步骤**：

1. HTTP/1.1，`Connection ""`；
2. 关闭 buffering/cache/gzip；
3. `X-Accel-Buffering: no`；
4. 长读超时；
5. 客户端断开 → 上游取消。

**分支**：上游断开关闭连接；客户端重连续传。
**终态**：事件逐条到达。

```mermaid
sequenceDiagram
    participant C as 客户端
    participant N as Nginx
    participant G as gateway
    C->>N: SSE
    N->>G: proxy(no buffer)
    G-->>N: event
    N-->>C: event
```

### 5.3 鉴权与限流

- `auth_request`/JWT 校验签名/过期；
- 注入 `X-Account-Id/X-Roles`；
- 剥离客户端同名头；
- 内部 mTLS/HMAC 信任链；
- 按 IP/账号限流，超限 429；
- 维护模式 503。

## 6. 接口与数据

### 6.1 接口

| 类型 | 名称 | 入参/出参 | 错误 |
|---|---|---|---|
| HTTP | `GET /` | — → index | — |
| HTTP | `GET /assets/*` | — → 资源 | — |
| SSE | `/api/runs/:id/events` | Last-Event-ID | — |
| HTTP | `GET /web-plugins/*` | — → 包 | — |

### 6.2 数据

| 数据 | 存储 | 键/索引 | 保留 |
|---|---|---|---|
| 静态资源 | 本地/CDN | hash | 长缓存 |
| 插件 manifest | 静态 | version | 短缓存 |

## 7. 权限、安全与审计

- 边缘不查业务库；
- 身份头只由边缘注入；
- 无效 token 401；
- 鉴权结果/限流计入日志；
- 伪造头剥离并计数。

## 8. 失败、降级与可观测性

| 场景 | 行为 | 错误码 | 告警 |
|---|---|---|---|
| 静态缺失 | 回退/404 | — | 无 |
| SSE 上游断开 | 关闭 | `STREAM_CLOSED` | 有 |
| 限流 | 429/503 | `RATE_LIMITED` | 有 |
| 维护 | 503 | `MAINTENANCE` | 有 |
| 鉴权不可用 | 拒绝 | `AUTH_UNAVAILABLE` | P1 |

可观测性：边缘 p95、5xx、429、SSE 首字节；日志不含 token。

## 9. 性能与质量场景

| 场景/指标 | 目标 | 验证 |
|---|---|---|
| 边缘 p95 | ≤50ms | 压测 |
| SSE 首字节 | ≤1s | e2e |
| 伪造头 | 100% 剥离 | 安全 |
| 无效 token | 0 转发 | 安全 |

## 10. 部署、发布与回滚

| 组件 | 副本/资源 | 网络 | 依赖 |
|---|---|---|---|
| Nginx | 2 | 公网 | gateway |
| gateway | 2+ | 内网 | NATS |

- 配置版本化，`openresty -t` 校验；
- 回滚保留旧配置；
- 发布后验证：静态、SSE、鉴权、限流。

## 11. 风险与开放问题

- 身份头伪造 → 剥离+内部签名；
- SSE 缓冲 → 配置回归；
- 限流误伤 → 分阈值；
- 插件包替换 → 签名+manifest；
- 开放问题：是否引入 WAF（v1 基础规则，Owner：边缘组）。

## 12. 测试与验收

| 层级 | 覆盖 |
|---|---|
| 静态 | 回退/缓存头 |
| SSE | 首字节/不缓冲 |
| 鉴权 | 401/头剥离 |
| 限流 | 429/维护 |

验收：

- Given /chat 直接访问，Then index.html；
- Given /assets/x，Then 长缓存；
- Given 聊天，Then 首字节 <1s 且逐条；
- Given 伪造 X-Account-Id，Then 被剥离。

## 13. 追溯与术语

| 需求 | 设计章节 |
|---|---|
| EDGE-001 | 4/5.1 |
| EDGE-002 | 4/5.2 |
| EDGE-005 | 5.3 |
| EDGE-009 | 4/6 |
| EDGE-011 | 5.3/7 |

术语：

- **upstream**：上游服务池；
- **auth_request**：边缘鉴权子请求；
- **SPA 回退**：未命中回 index.html；
- **身份头**：边缘注入的账号/角色。
