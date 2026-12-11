# 中台服务与 RBAC 设计

> 状态：设计稿 · 负责人：Admin 组 · 关联需求：ADMS-001、ADMS-002、ADMS-003、ADMS-006、ADMS-007、ADMS-008、ADMS-009
> 上级：[总体设计](../01-总体设计.md) · 管理 Web：[01-管理Web设计](01-管理Web设计.md) · 模型：[03-模型配额与日志设计](03-模型配额与日志设计.md)

## 1. 背景、目标与非目标

### 1.1 背景与问题

管理 API 要处理账号、配置、审计、SSO/SCIM。如果与用户服务共用鉴权：

- 用户 token 可能调管理接口；
- 权限矩阵不清晰；
- 配置变更无法回滚。

**不做的后果**：越权管理；配置误改无法恢复；审计断链。

### 1.2 目标与非目标

目标：

- 独立 admin API/鉴权，不接受用户 token；
- 角色→权限点，默认拒绝；
- 租户/账号 CRUD、SSO/SCIM；
- 配置版本化、可回滚；
- 写操作强制审计。

非目标：

- 不实现管理 UI（见 01）；
- 不实现模型网关（见 03）；
- 不做跨租户数据共享。

### 1.3 约束与假设

- `/api/admin/*` 独立鉴权；
- 管理员角色独立于用户角色；
- 审计写失败则拒绝写操作；
- 配置版本+1，失败回退；
- SCIM 失败保留上次数据。

## 2. 上下文与边界

| 外部系统/角色 | 关系 | 接口/协议 | 信任边界 |
|---|---|---|---|
| 管理 Web | 调用 API | HTTPS | admin token |
| IdP/SCIM | 登录/同步 | HTTPS | 外部 |
| 账号/项目/计量 | 领域服务 | 内部 API | 内部 |
| PG | 租户/RBAC/审计 | SQL | 内部 |

- 系统边界：本文负责中台 API 与服务治理；不负责 UI；
- 数据边界：管理员/角色/配置/审计在 PG；
- 信任边界：只信任 admin 身份；用户 token 一律拒绝。

## 3. 方案决策

| 方案 | 核心思路 | 代价/风险 | 结论 |
|---|---|---|---|
| A 与用户服务共用 | 简单 | 边界模糊 | 不采用 |
| B 独立 admin-service（采用） | 隔离、可审计 | 多一套服务 | **采用** |
| C 纯手工运维 | 简单 | 易错 | 不采用 |

- 选择理由：管理操作权限/审计要求更高；
- 为什么不是 A：token/角色混用；
- 为什么不是 C：配置/账号无法规模化；
- 新增问题与缓解：
  - 角色膨胀 → 固定角色+最小权限；
  - SSO 误配 → 测试+审计；
  - 审计篡改 → append-only。
- 验证指标：用户 token 403、写操作 100% 审计、配置可回滚。

## 4. 总体方案

### 4.1 文字说明

**组成**：`AdminAPI`（接口）、`RbacService`（角色/权限）、`TenantService`（租户/账号）、`AuditService`（审计）、`ConfigService`（配置）、`ScimService`（同步）。

**主路径**：管理端请求 → 边缘/gateway 校验 admin token → AdminAPI 校验 RBAC → 调领域服务 → 写审计 → 返回。配置变更先校验再版本+1。

**边界与失败点**：admin API 不暴露给用户端。失败点：非 admin 403、审计失败拒绝写、配置非法拒绝、SCIM 失败保留旧数据。

### 4.2 架构图

```mermaid
flowchart TB
    W["管理 Web"] --> G["gateway/边缘"]
    G --> A["AdminAPI"]
    A --> R["RbacService"]
    A --> T["TenantService"]
    A --> C["ConfigService"]
    A --> AU["AuditService"]
    R --> DB[("PG")]
```

图后说明：

- admin token 与用户 token 分离；
- RBAC 在每个写接口前执行；
- 配置版本化，失败回退；
- 审计先写后返回。

### 4.3 组件职责

| 组件 | 职责 | 输入/输出 | 不负责 |
|---|---|---|---|
| AdminAPI | 接口/校验 | 请求 → 结果 | 领域逻辑 |
| RbacService | 角色/权限 | 角色 → 允许 | 账号 |
| TenantService | 租户/账号 | CRUD → 记录 | 配置 |
| AuditService | 审计 | 事件 → PG | 告警 |
| ConfigService | 配置版本 | 变更 → 新版本 | 业务 |
| ScimService | 用户/组同步 | SCIM → 账号 | 登录 |

## 5. 关键流程

### 5.1 管理请求

**触发**：管理端调用 `/api/admin/*`。
**参与方**：gateway、AdminAPI、RBAC。
**步骤**：

1. 校验 admin token；
2. 校验 RBAC 权限点；
3. 调领域服务；
4. 写审计；
5. 返回结果。

**分支**：用户 token 403；无权限 403；审计失败拒绝写。
**终态**：成功且可审计。

```mermaid
sequenceDiagram
    participant W as 管理 Web
    participant A as AdminAPI
    participant R as RBAC
    W->>A: request
    A->>R: check
    R-->>A: allow
    A-->>W: result
```

### 5.2 配置变更

**触发**：管理员修改开关/维护模式/保留策略。
**参与方**：ConfigService、RBAC、审计。
**步骤**：

1. 校验权限；
2. 校验配置值；
3. 版本+1、写审计；
4. 失效缓存；
5. 读取失败回退上一版本。

**分支**：非法拒绝；失败回滚；并发冲突 409。
**终态**：新配置生效；可回滚。

```mermaid
flowchart LR
    A["修改"] --> B["校验"]
    B --> C{"合法?"}
    C -->|"否"| D["拒绝"]
    C -->|"是"| E["版本+1/审计"]
```

### 5.3 SSO/SCIM

- 配置 SAML/OIDC IdP；
- SCIM 同步用户/组，映射角色；
- 同步失败保留上次数据并告警；
- 组映射变更审计；
- 登录仍走 IdP 校验。

## 6. 接口与数据

### 6.1 接口

| 类型 | 名称 | 入参/出参 | 错误 |
|---|---|---|---|
| HTTP | `GET/POST /api/admin/accounts` | 账号/角色 | `FORBIDDEN` |
| HTTP | `PATCH /api/admin/config` | 配置 → 版本 | `INVALID_CONFIG` |
| HTTP | `GET /api/admin/audit` | filter → 结果 | — |
| HTTP | `POST /api/admin/scim/sync` | — → job | `SCIM_FAILED` |

### 6.2 数据

| 数据 | 存储 | 键/索引 | 保留 |
|---|---|---|---|
| 管理员 | PG `admin_users` | account/role | 长期 |
| 角色 | PG `admin_roles` | role | 长期 |
| 配置 | PG `tenant_config` | tenant/version | 长期 |
| 审计 | PG `audit_logs` | actor/action | 合规 |

## 7. 权限、安全与审计

- 独立鉴权，不接受用户 token；
- 所有写操作审计；
- 敏感配置脱敏；
- 角色变更/配置变更立即生效；
- 审计 append-only。

## 8. 失败、降级与可观测性

| 场景 | 行为 | 错误码 | 告警 |
|---|---|---|---|
| 用户 token | 403 | `FORBIDDEN` | 有 |
| 审计失败 | 拒绝写 | `AUDIT_FAILED` | 有 |
| 配置非法 | 拒绝 | `INVALID_CONFIG` | 无 |
| SCIM 失败 | 保留旧数据 | `SCIM_FAILED` | 有 |
| 迁移失败 | 不启动 | `MIGRATION_FAILED` | 有 |

可观测性：指标 API 延迟、403、配置变更、SCIM 同步；日志 `adminId/action/result`。

## 9. 性能与质量场景

| 场景/指标 | 目标 | 验证 |
|---|---|---|
| 管理 API | p95 ≤500ms | 压测 |
| 越权 | 403 且审计 | 安全 |
| 配置回滚 | 旧版本生效 | 集成 |
| 健康检查 | readyz 准确 | 部署 |

## 10. 部署、发布与回滚

| 组件 | 副本/资源 | 网络 | 依赖 |
|---|---|---|---|
| admin-service | 2+ | 内网 | PG/IdP |
| admin-web | 1+ | 公网 | admin-service |

- 配置/角色 schema 只加不删；
- 回滚保留旧版本；配置可回退；
- 发布后验证：鉴权、配置、审计、SCIM。

## 11. 风险与开放问题

- 角色膨胀 → 固定角色+最小权限；
- SSO 误配 → 测试+审计；
- 审计篡改 → append-only；
- 配置漂移 → 版本化+审计；
- 开放问题：是否支持多租户独立管理员（v1 单租户，Owner：Admin 组）。

## 12. 测试与验收

| 层级 | 覆盖 |
|---|---|
| 单元 | RBAC、配置版本 |
| 集成 | 账号/配置/审计/SCIM |
| 安全 | 用户 token、越权 |
| 故障 | 审计失败、SCIM 失败 |

验收：

- Given 用户 token，Then 403；
- Given 写操作，Then 审计；
- Given 无权限，Then 403；
- Given 审计失败，Then 拒绝写。

## 13. 追溯与术语

| 需求 | 设计章节 |
|---|---|
| ADMS-001 | 4/5.1 |
| ADMS-002/003 | 4/5.1/7 |
| ADMS-006/007 | 4/5.2/6 |
| ADMS-008/009 | 4/5.3/6 |

术语：

- **租户**：账号/组织的隔离边界；
- **RBAC**：基于角色的权限；
- **SCIM**：用户/组同步协议；
- **fail closed**：审计失败即拒绝。
