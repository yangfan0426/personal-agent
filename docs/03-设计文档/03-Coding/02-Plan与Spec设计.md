# Plan 与 Spec 设计

> 状态：设计稿 · 负责人：Coding 组 · 关联需求：CODE-003、CODEU-002
> 上级：[总体设计](../01-总体设计.md) · 仓库：[01-仓库与索引设计](01-仓库与索引设计.md) · 编辑：[03-编辑与Diff设计](03-编辑与Diff设计.md)

## 1. 背景、目标与非目标

### 1.1 背景与问题

Agent 直接改代码风险很高：范围不清、文件选错、改完不知道怎么验证。用户需要先看到“要改什么、怎么验证、有什么风险”，再决定是否执行。

如果只给一段聊天摘要：

- 无法判断影响面；
- 执行时容易偏离；
- 出问题无法追责。

**不做的后果**：误改生产代码、返工、用户不敢授权。

### 1.2 目标与非目标

目标：

- 先 Plan、后执行，**未批准不写文件**；
- Plan 可审阅：文件、步骤、验证命令、风险；
- Spec 固化范围/验收/回滚；
- 执行偏离或代码变化时重新批准。

非目标：

- 不实现 diff 应用（见 03）；
- 不实现验证命令（见 04）；
- 不实现 PR（见 05）。

### 1.3 约束与假设

- Plan/Spec 绑定 `repoHead + planHash`；
- 用户可逐条批准/驳回/修改；
- 批准后才创建 worktree；
- 计划变更需重新批准；
- 计划存 PG，关联需求与仓库 head。

## 2. 上下文与边界

| 外部系统/角色 | 关系 | 接口/协议 | 信任边界 |
|---|---|---|---|
| 用户 | 审阅/批准/驳回 | HTTPS | 已鉴权 |
| Agent | 生成/执行 Plan | 内部 API | 内部 |
| 仓库索引 | 文件/符号/地图 | 内部 API | 项目授权 |
| PG | Plan/Spec/审批 | SQL | 内部 |

- 系统边界：本文负责“计划与批准”，不负责代码修改与验证；
- 数据边界：Plan/Spec/审批在 PG；
- 信任边界：Agent 生成的计划不可信，必须经用户批准。

## 3. 方案决策

| 方案 | 核心思路 | 代价/风险 | 结论 |
|---|---|---|---|
| A 直接编辑 | 快 | 不可控、返工多 | 不采用 |
| B Plan 只做聊天摘要 | 轻 | 无法验收 | 不采用 |
| C Plan + Spec 固化（采用） | 可审阅/可验收 | 需用户批准 | **采用** |

- 选择理由：把“范围/验证/回滚”变成可审阅契约，降低误改；
- 为什么不是 A：高风险且不可追溯；
- 为什么不是 B：摘要无法绑定文件与验证；
- 新增问题与缓解：
  - 审批疲劳 → 摘要 + 风险分级；
  - 批准后代码漂移 → 绑定 head，变化重批；
  - 计划过粗 → 强制字段（文件/验证/风险）。
- 验证指标：未批准写文件 0；批准后偏离可检测；回滚可执行。

## 4. 总体方案

### 4.1 文字说明

**组成**：`PlanGenerator`（生成）、`PlanService`（状态/审批）、`SpecStore`（契约）、`DriftDetector`（偏离检测）。

**主路径**：用户提出任务 → PlanGenerator 结合仓库地图生成步骤/文件/验证/风险 → PlanService 提交待审 → 用户批准/修改/驳回 → 生成 Spec 并绑定 head/planHash → 允许创建 worktree 执行。

**边界与失败点**：Plan 不直接执行；批准不创建分支，只解锁执行。失败点：生成失败（不建 worktree）、批准超时（保持 pending）、执行偏离（暂停重批）、head 变化（superseded）。

### 4.2 架构图

```mermaid
flowchart TB
    U["用户"] --> PG["PlanGenerator"]
    PG --> PS["PlanService"]
    PS --> U
    U -->|"approve"| PS
    PS --> SP["SpecStore"]
    PS --> DD["DriftDetector"]
    PS --> WT["worktree"]
```

图后说明：

- Plan 是步骤，Spec 是批准后的契约；
- 批准绑定 planHash/head，防替换；
- 偏离检测在执行侧，暂停而非继续；
- 计划存 PG，可回放。

### 4.3 组件职责

| 组件 | 职责 | 输入/输出 | 不负责 |
|---|---|---|---|
| PlanGenerator | 生成步骤/文件/验证 | 任务/索引 → Plan | 执行 |
| PlanService | 状态机/审批 | Plan → approved | 代码修改 |
| SpecStore | 固化契约 | 批准结果 → Spec | 计划生成 |
| DriftDetector | 偏离检测 | 执行/Plan → 标记 | 自动修正 |

## 5. 关键流程

### 5.1 生成与提交 Plan

**触发**：用户提出 Coding 任务。
**参与方**：PlanGenerator、索引、PlanService。
**步骤**：

1. 读取仓库地图/相关文件；
2. 生成目标、步骤、改动文件、验证命令、风险；
3. 计算 `planHash`；
4. 提交 pending，等待用户。

**分支**：生成失败返回错误，不建 worktree；无法定位文件则要求澄清。
**终态**：pending；用户可见。

```mermaid
sequenceDiagram
    participant U as 用户
    participant A as Agent
    participant P as PlanService
    U->>A: 任务
    A->>P: submit(plan)
    P-->>U: 审阅
```

### 5.2 批准与执行

**触发**：用户批准 Plan。
**参与方**：PlanService、SpecStore、worktree。
**步骤**：

1. 校验批准人权限；
2. 绑定 `planHash + head`；
3. 生成 Spec（范围/非目标/验收/回滚）；
4. 允许创建 worktree；
5. 执行按步骤推进。

**分支**：驳回 → 不执行；修改 → 新 planHash 重新批准；head 变化 → superseded。
**终态**：approved/executing；可回滚。

```mermaid
stateDiagram-v2
    [*] --> draft
    draft --> pending: submit
    pending --> approved: approve
    pending --> rejected: reject
    approved --> superseded: head/plan changed
    approved --> executing: start
    executing --> done: verified
    executing --> paused: drift
    paused --> pending: re-approve
```

### 5.3 偏离与重新批准

- 执行步骤/文件与 Plan 不一致 → 暂停；
- 代码 head 变化 → 批准失效；
- 用户修改 Plan → 新 hash，重新批准；
- 偏离记录写审计，不自动继续。

## 6. 接口与数据

### 6.1 接口

| 类型 | 名称 | 入参/出参 | 错误 |
|---|---|---|---|
| HTTP | `POST /api/coding/plans` | task → planId | `PLAN_FAILED` |
| HTTP | `POST /api/coding/plans/:id/approve` | — → Spec | `HEAD_CHANGED` |
| HTTP | `POST /api/coding/plans/:id/reject` | reason → ok | — |
| 内部 | `plan.drift` | step/actual → 标记 | — |

### 6.2 数据

| 数据 | 存储 | 键/索引 | 保留 |
|---|---|---|---|
| Plan | PG `plans` | id/task/status | 90 天 |
| 步骤 | PG `plan_steps` | plan/seq | 随 Plan |
| Spec | PG `specs` | planId | 随 Plan |
| 审批 | PG `approvals` | planId | 90 天 |

## 7. 权限、安全与审计

- 批准人需项目写权限；
- 未批准禁止写文件/执行变更命令；
- 批准绑定 planHash/head，防替换；
- 批准/驳回/变更/偏离写审计。

## 8. 失败、降级与可观测性

| 场景 | 行为 | 错误码 | 告警 |
|---|---|---|---|
| 生成失败 | 不建 worktree | `PLAN_FAILED` | 有 |
| 批准超时 | 保持 pending | — | 无 |
| 执行偏离 | 暂停重批 | `PLAN_DRIFT` | 有 |
| head 变化 | 批准失效 | `HEAD_CHANGED` | 有 |
| 无权限批准 | 403 | `FORBIDDEN` | 有 |

可观测性：指标 Plan 生成时长、批准率、偏离次数；日志 `planId/taskId/status`。

## 9. 性能与质量场景

| 场景/指标 | 目标 | 验证 |
|---|---|---|
| Plan 生成 | p95 ≤30s | 集成 |
| 未批准写文件 | 0 | 安全 |
| 批准后 head 变化 | 100% 失效 | 用例 |
| 偏离检测 | 100% 暂停 | 集成 |

## 10. 部署、发布与回滚

| 组件 | 副本/资源 | 网络 | 依赖 |
|---|---|---|---|
| coding-worker | 2+ | NATS 内网 | Git/PG/沙箱 |

- Plan/Spec schema 只加不删；
- 回滚保留旧版本；已批准 Plan 不迁移；
- 发布后验证：生成、批准、偏离、回滚。

## 11. 风险与开放问题

- Plan 过粗 → 强制文件/验证/风险字段；
- 批准后漂移 → 绑定 head；
- 审批疲劳 → 风险分级 + 摘要；
- 计划不可执行 → 生成前查索引/构建命令；
- 开放问题：是否支持多方案 Plan 对比（v1 不做，Owner：Coding 组）。

## 12. 测试与验收

| 层级 | 覆盖 |
|---|---|
| 单元 | 状态机、hash、权限 |
| 集成 | 生成→批准→执行 |
| 安全 | 未批准写文件、参数替换 |
| 故障 | head 变化、偏离 |

验收：

- Given 未批准 Plan，Then 写文件被拒；
- Given 批准，Then 创建 worktree 并执行；
- Given 步骤变更，Then 需重批；
- Given head 变化，Then 批准失效。

## 13. 追溯与术语

| 需求 | 设计章节 |
|---|---|
| CODE-003 | 4/5.1/5.2 |
| CODEU-002 | 5.2/6 |

术语：

- **Plan**：执行步骤与影响面；
- **Spec**：批准后的范围/验收契约；
- **planHash**：计划内容哈希，绑定批准；
- **漂移**：执行与 Plan 不一致。
