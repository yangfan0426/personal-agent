# 登录与 OIDC 设计

> 状态：设计稿 · 负责人：Account 组 · 关联需求：ACCT-001、ACCT-015、BE-010
> 前端：WEB-001/002、AND-010、DESK-013
> 上级：[总体设计](../01-总体设计.md) · 配对：[02-配对与令牌设计](02-配对与令牌设计.md)

## 1. 背景、目标与非目标

### 1.1 背景与问题

Web/Android/Desktop 都要用同一个账号，但各自有本地存储、后台恢复、版本差异。如果每个端自己实现登录：

- 账号重复/不一致；
- token 生命周期不一致；
- 旧版本客户端调用新 API 直接报错。

如果使用长期 token：

- 泄露后长期有效，无法回收。

**不做的后果**：多端账号割裂；token 泄露无法止损；旧端错误不可解释。

### 1.2 目标与非目标

目标：

- 一个账号通行所有端（OIDC + PKCE）；
- access 短时效、refresh 轮换；
- 启动可静默恢复；
- 版本过低明确返回 426；
- 无匿名模式。

非目标：

- 不实现设备配对（见 02）；
- 不实现节点调用（见 04）；
- 不自建密码体系。

### 1.3 约束与假设

- OIDC Authorization Code + PKCE；
- access TTL 15min，refresh 30 天且一次性；
- refresh 重用触发整族吊销；
- Desktop 本地模式也先登录；
- 版本门禁由边缘 `minVersions` 下发。

## 2. 上下文与边界

| 外部系统/角色 | 关系 | 接口/协议 | 信任边界 |
|---|---|---|---|
| OIDC IdP | 登录 | HTTPS | 外部，只信任签名/claims |
| 客户端 | 登录/刷新 | HTTPS | 公开 |
| account-service | 换 token/校验 | 内部 API | 内部 |
| 边缘 | 版本门禁 | 配置 | 公开 |

- 系统边界：本文负责“登录与令牌”；不负责设备/节点；
- 数据边界：账号/会话/令牌哈希在 PG；
- 信任边界：客户端不可信；IdP 只信任签名。

## 3. 方案决策

| 方案 | 核心思路 | 代价/风险 | 结论 |
|---|---|---|---|
| A 自建密码 | 简单 | 安全责任大、MFA 难 | 不采用 |
| B OIDC + 设备令牌（采用） | 标准、可换 IdP | 需 IdP | **采用** |
| C 长期 token | 简单 | 泄露风险高 | 不采用 |

- 选择理由：OIDC 能复用企业 IdP/MFA，减少自建风险；
- 为什么不是 A：密码/MFA/找回都要自建；
- 为什么不是 C：无法轮换/吊销；
- 新增问题与缓解：
  - refresh 被盗 → 轮换 + 重用检测；
  - IdP 故障 → 明确错误，不匿名降级；
  - 旧端 → 426 门禁。
- 验证指标：登录 p95、刷新成功率、重用检出、旧端 426。

## 4. 总体方案

### 4.1 文字说明

**组成**：`AuthService`（换 token）、`TokenValidator`（校验）、`AccountService`（账号）、`RevocationService`（吊销）。

**主路径**：客户端走 OIDC 拿 code → account-service 用 code+verifier 换 access/refresh → 后续请求带 access → 边缘/gateway 校验 → 过期用 refresh 轮换 → 启动时用 refresh 静默恢复。

**边界与失败点**：登录不创建匿名账号；token 不落日志。失败点：IdP 不可用（401/503）、refresh 失效（重新登录）、版本过低（426）、账号锁定（401）。

### 4.2 架构图

```mermaid
flowchart TB
    C["客户端"] --> I["OIDC IdP"]
    I -->|"code"| C
    C --> A["account-service"]
    A --> T["access/refresh"]
    T --> C
    A --> DB[("PG accounts/auth_sessions")]
    C --> E["边缘/gateway 校验"]
```

图后说明：

- code 只在后端换 token，不经过前端日志；
- refresh 只存哈希，轮换后旧值失效；
- 边缘只校验签名/过期，不查业务库；
- 版本门禁在边缘，未到业务层即拦截。

### 4.3 组件职责

| 组件 | 职责 | 输入/输出 | 不负责 |
|---|---|---|---|
| AuthService | code→token/刷新 | code/refresh → token | 账号资料 |
| TokenValidator | 签名/过期/claims | access → claims | 吊销 |
| AccountService | 账号 upsert | sub/email → account | 登录 |
| RevocationService | 吊销会话/族 | account/session → ok | 校验 |

## 5. 关键流程

### 5.1 登录

**触发**：客户端未登录或 refresh 失效。
**参与方**：客户端、IdP、AuthService。
**步骤**：

1. 客户端生成 verifier/challenge，跳转 IdP；
2. IdP 回调 code；
3. 客户端把 code+verifier 发给 AuthService；
4. AuthService 校验并换 token；
5. upsert 账号，创建 auth_session；
6. 返回 access/refresh。

**分支**：code 无效 401；IdP 不可用 503；账号锁定 401。
**终态**：已登录，token 可用。

```mermaid
sequenceDiagram
    participant C as 客户端
    participant I as IdP
    participant A as AuthService
    C->>I: authorize + PKCE
    I-->>C: code
    C->>A: code + verifier
    A-->>C: access/refresh
```

### 5.2 刷新与轮换

**触发**：access 过期。
**参与方**：AuthService、RevocationService。
**步骤**：

1. 校验 refresh 哈希与状态；
2. 标记旧 refresh 已用；
3. 签发新 access/refresh（同 family）；
4. 若检测到旧 refresh 重用 → 吊销整族；
5. 返回新 token。

**分支**：refresh 失效 → 重新登录；重用 → 吊销并告警。
**终态**：新 token 生效；旧 token 失效。

```mermaid
flowchart LR
    A["refresh"] --> B{"有效?"}
    B -->|"否"| C["重新登录"]
    B -->|"是"| D["轮换"]
    D --> E["旧值失效"]
    D -->|"重用"| F["吊销族"]
```

### 5.3 静默恢复与版本门禁

- 启动先读安全存储的 refresh；
- 有效则静默换 access，不弹登录；
- 无效则进登录页；
- 边缘按 `minVersions` 拦截旧客户端（426）；
- 版本门禁不绕过，提示升级。

## 6. 接口与数据

### 6.1 接口

| 类型 | 名称 | 入参/出参 | 错误 |
|---|---|---|---|
| HTTP | `POST /api/auth/session` | code/verifier → token | `INVALID_CODE` |
| HTTP | `POST /api/auth/refresh` | refresh → token | `REFRESH_INVALID` |
| HTTP | `POST /api/auth/logout` | refresh → ok | — |
| HTTP | `GET /api/client-config` | — → minVersions | — |

### 6.2 数据

| 数据 | 存储 | 键/索引 | 保留 |
|---|---|---|---|
| 账号 | PG `accounts` | oidc_sub/email | 软删 |
| 登录会话 | PG `auth_sessions` | refresh_hash/family | 30 天 |
| 登录审计 | PG `login_audit` | account/result | 90 天 |

## 7. 权限、安全与审计

- 登录/刷新/失败写审计（不含 token）；
- token 不落日志/前端明文；
- 吊销账号立即失效；
- 管理端可强制下线会话；
- PKCE 防授权码拦截。

## 8. 失败、降级与可观测性

| 场景 | 行为 | 错误码 | 告警 |
|---|---|---|---|
| IdP 不可用 | 明确错误，不匿名 | `IDP_UNAVAILABLE` | 有 |
| code 无效 | 401 | `INVALID_CODE` | 有 |
| refresh 失效 | 重新登录 | `REFRESH_INVALID` | 无 |
| refresh 重用 | 吊销族 | `TOKEN_REUSE` | P1 |
| 版本过低 | 426 | `CLIENT_UPGRADE_REQUIRED` | 有 |
| 账号锁定 | 401 | `ACCOUNT_LOCKED` | 有 |

可观测性：指标登录/刷新成功率、426 比例、重用次数；日志 `accountId/action/result`。

## 9. 性能与质量场景

| 场景/指标 | 目标 | 验证 |
|---|---|---|
| 登录 | p95 ≤1.5s | 压测 |
| 刷新 | p95 ≤500ms | 压测 |
| refresh 重用 | 100% 检出 | 安全 |
| 静默恢复 | 有效 refresh 成功 | e2e |

## 10. 部署、发布与回滚

| 组件 | 副本/资源 | 网络 | 依赖 |
|---|---|---|---|
| account-service | 2+ | NATS 内网 | PG/IdP |
| 边缘 | 2 | 公网 | account-service |

- token 格式/claims 只加不删；
- 回滚保留旧版本；已签发 token 到期自然失效；
- 发布后验证：登录、刷新、重用、门禁。

## 11. 风险与开放问题

- refresh 被盗 → 轮换 + 重用检测；
- IdP 故障 → 明确错误，不匿名；
- 客户端存储泄露 → Keystore/safeStorage；
- 版本兼容 → 426 门禁；
- 开放问题：是否支持多 IdP（v1 单 IdP，Owner：Account 组）。

## 12. 测试与验收

| 层级 | 覆盖 |
|---|---|
| 单元 | token 校验、轮换、门禁 |
| 集成 | 登录/刷新/吊销 |
| 安全 | 重用、PKCE、token 泄露 |
| 故障 | IdP 不可用 |

验收：

- Given 未登录，Then 401；
- Given 有效 refresh，Then 静默恢复；
- Given 旧版本，Then 426；
- Given refresh 重用，Then 吊销族。

## 13. 追溯与术语

| 需求 | 设计章节 |
|---|---|
| ACCT-001 | 4/5.1/6 |
| ACCT-015 | 5.3/8 |
| BE-010 | 4/5.1 |

术语：

- **PKCE**：授权码 + 校验器；
- **access token**：短期 API 凭证；
- **refresh token**：轮换的长期凭证；
- **token family**：同一登录衍生的令牌组。
