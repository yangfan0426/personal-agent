# Git 与 PR 设计

> 状态：设计稿 · 负责人：Coding 组 · 关联需求：CODE-006、CODE-007
> 上级：[总体设计](../01-总体设计.md) · 验证：[04-验证与终端设计](04-验证与终端设计.md) · 规则：[06-规则文件设计](06-规则文件设计.md)

## 1. 背景、目标与非目标

### 1.1 背景与问题

代码改完并验证后，需要提交、推送、开 PR、等评审。如果直接在主分支提交：

- 污染主干；
- 无法并行任务；
- 评审/CI 结果无法回到 Agent。

如果只产生 patch 不提交：

- 无法触发 CI/评审；
- 用户还要手工搬运。

**不做的后果**：Coding 流程停在“本地改完”，无法交付；或绕过评审直接合并。

### 1.2 目标与非目标

目标：

- 每任务独立 worktree + 分支；
- 验证通过后提交，提交关联任务/Plan；
- PR 描述含变更/验证；checks/review 回传 Agent；
- 合并按项目策略，合并后清理。

非目标：

- 不实现 diff 生成（见 03）；
- 不实现验证（见 04）；
- 不实现代码托管平台本身。

### 1.3 约束与假设

- 分支命名 `pa/<taskId>`；
- 保护分支禁止直推；
- 默认不自动合并，需项目显式允许；
- PR 平台通过 webhook/轮询回传；
- 凭据使用短期 token，不落盘。

## 2. 上下文与边界

| 外部系统/角色 | 关系 | 接口/协议 | 信任边界 |
|---|---|---|---|
| Git 仓库 | 分支/提交/保护规则 | HTTPS/SSH | 项目授权 |
| worktree | 提交来源 | 文件系统 | 隔离 |
| PR 平台 | PR/checks/review | HTTPS/webhook | 外部 |
| PG | 任务/PR 状态 | SQL | 内部 |

- 系统边界：本文负责“提交与 PR 生命周期”；不负责代码内容与验证结果；
- 数据边界：提交/PR 状态在 PG，代码在 Git；
- 信任边界：PR 平台 webhook 需验签；review 内容不可信。

## 3. 方案决策

| 方案 | 核心思路 | 代价/风险 | 结论 |
|---|---|---|---|
| A 主干直接提交 | 快 | 污染主干、无法并行 | 不采用 |
| B 每任务分支 + PR（采用） | 隔离、可评审 | 需清理分支 | **采用** |
| C 只产生 patch | 安全 | 无法 CI/评审 | 不采用 |

- 选择理由：分支/PR 是团队协作基线，CI 与评审都挂在 PR 上；
- 为什么不是 A：高风险且不可回滚；
- 为什么不是 C：交付链路断裂；
- 新增问题与缓解：
  - 分支残留 → 合并/关闭后清理；
  - force push → 禁止/审批；
  - PR 平台限流 → 重试/手动兜底。
- 验证指标：提交可追溯、PR 可创建、checks 失败不合并、保护分支 0 直推。

## 4. 总体方案

### 4.1 文字说明

**组成**：`BranchManager`（分支）、`CommitService`（提交）、`PrService`（PR）、`ReviewIngest`（checks/review）、`Cleanup`（回收）。

**主路径**：验证通过 → CommitService 在 worktree 提交（消息关联任务/Plan）→ 推送 `pa/<taskId>` → PrService 创建 PR（描述含变更/验证）→ ReviewIngest 收集 checks/review → 通过则按策略合并 → Cleanup 回收 worktree/分支。

**边界与失败点**：提交只在 worktree，不直接改主干；PR 不自动合并，除非项目配置。失败点：分支冲突（rebase 提示）、PR 创建失败（保留 commit）、checks 失败（回填修复）、保护分支直推（拒绝）、合并冲突（交用户）。

### 4.2 架构图

```mermaid
flowchart TB
    W["worktree"] --> C["CommitService"]
    C --> B["BranchManager"]
    B --> G[("Git 仓库")]
    C --> P["PrService"]
    P --> PR[("PR 平台")]
    PR --> R["ReviewIngest"]
    R --> C
    P --> CL["Cleanup"]
```

图后说明：

- 提交前必须有验证结果；
- 推送只推任务分支，不推主干；
- checks/review 回到 Agent 作为修复输入；
- 合并后清理 worktree 与分支。

### 4.3 组件职责

| 组件 | 职责 | 输入/输出 | 不负责 |
|---|---|---|---|
| BranchManager | 创建/删除分支 | task/base → branch | 提交内容 |
| CommitService | 提交/消息 | worktree → commit | 验证 |
| PrService | 创建 PR/描述 | 分支 → PR | 评审决策 |
| ReviewIngest | 收集 checks/review | webhook/轮询 → 状态 | 修复 |
| Cleanup | 回收 worktree/分支 | 任务 → 清理 | 代码审核 |

## 5. 关键流程

### 5.1 提交

**触发**：验证通过。
**参与方**：CommitService、BranchManager、Git。
**步骤**：

1. 校验验证结果与 commit 对应；
2. 确认分支为 `pa/<taskId>`；
3. 生成提交消息（任务/Plan/验证）；
4. 提交到 worktree；
5. 推送分支。

**分支**：验证未通过不提交；分支冲突提示 rebase；保护分支直推拒绝。
**终态**：commit 可追溯；推送成功。

```mermaid
sequenceDiagram
    participant C as CommitService
    participant G as Git
    C->>G: commit(worktree)
    G-->>C: sha
    C->>G: push(task branch)
    G-->>C: ok
```

### 5.2 创建 PR 与 checks

**触发**：分支推送成功。
**参与方**：PrService、PR 平台、ReviewIngest。
**步骤**：

1. 创建 PR，描述含 Plan/变更/验证；
2. 触发 CI/checks；
3. ReviewIngest 轮询/webhook 收集状态；
4. checks 失败 → 回填 Agent 修复；
5. 通过后等待 review。

**分支**：PR 创建失败保留 commit，提示手动；checks 超时标记；review 要求修改则回到编辑。
**终态**：PR 可评审；checks 通过/失败可见。

```mermaid
flowchart LR
    A["push"] --> B["create PR"]
    B --> C["checks"]
    C -->|"失败"| D["回填修复"]
    C -->|"通过"| E["review"]
    E -->|"要求修改"| D
    E -->|"通过"| F["merge"]
```

### 5.3 合并与清理

- 合并策略由项目配置（squash/merge）；
- 保护分支禁止直推；
- 合并后删除任务分支/worktree；
- PR 关闭未合并也清理；
- 合并/关闭写审计。

## 6. 接口与数据

### 6.1 接口

| 类型 | 名称 | 入参/出参 | 错误 |
|---|---|---|---|
| HTTP | `POST /api/coding/commit` | task/verify → sha | `VERIFY_REQUIRED` |
| HTTP | `POST /api/coding/pr` | branch → prUrl | `PR_FAILED` |
| webhook | `pr.review` | prId/checks/review | — |
| HTTP | `POST /api/coding/pr/:id/merge` | strategy → ok | `PROTECTED_BRANCH` |

### 6.2 数据

| 数据 | 存储 | 键/索引 | 保留 |
|---|---|---|---|
| 任务/分支 | PG `coding_tasks` | taskId/branch | 90 天 |
| 提交 | PG `commits` | task/sha | 90 天 |
| PR | PG `pull_requests` | task/prUrl | 90 天 |
| PR 事件 | PG `pr_events` | prId/type | 90 天 |

## 7. 权限、安全与审计

- 合并需项目写权限；保护分支禁止直推；
- 提交/PR/合并/force push 写审计；
- PR 不自动合并，除非项目显式允许；
- token 不落盘/不写日志；
- webhook 验签。

## 8. 失败、降级与可观测性

| 场景 | 行为 | 错误码 | 告警 |
|---|---|---|---|
| 未验证提交 | 拒绝 | `VERIFY_REQUIRED` | 有 |
| 分支冲突 | 提示 rebase | `BRANCH_CONFLICT` | 有 |
| PR 创建失败 | 保留 commit | `PR_FAILED` | 有 |
| checks 失败 | 回填修复 | `CHECKS_FAILED` | 有 |
| 保护分支直推 | 拒绝 | `PROTECTED_BRANCH` | 有 |
| 合并冲突 | 交用户 | `MERGE_CONFLICT` | 有 |

可观测性：指标提交/PR/合并成功率、checks 时长、冲突率；日志 `taskId/sha/prUrl/status`。

## 9. 性能与质量场景

| 场景/指标 | 目标 | 验证 |
|---|---|---|
| 任务隔离 | 分支/worktree 独立 | 用例 |
| 提交可追溯 | 关联任务/Plan | 集成 |
| 保护分支 | 100% 拒绝直推 | 安全 |
| PR 失败 | commit 保留可重试 | 故障 |

## 10. 部署、发布与回滚

| 组件 | 副本/资源 | 网络 | 依赖 |
|---|---|---|---|
| coding-worker | 2+ | NATS 内网 | Git/PR/PG |

- 分支/PR schema 只加不删；
- 回滚保留旧版本；已推送分支不删除；
- 发布后验证：提交、PR、checks、合并。

## 11. 风险与开放问题

- 分支残留 → 合并/关闭清理；
- force push 覆盖 → 禁止/审批；
- PR 平台限流 → 重试/手动；
- webhook 丢失 → 轮询补偿；
- 开放问题：是否支持多仓库 PR（v1 单仓库，Owner：Coding 组）。

## 12. 测试与验收

| 层级 | 覆盖 |
|---|---|
| 单元 | 分支命名、提交消息、权限 |
| 集成 | 提交/PR/checks/合并 |
| 安全 | 保护分支、token |
| 故障 | PR 失败、webhook 丢失 |

验收：

- Given 任务，Then 独立 worktree/分支；
- Given checks 失败，Then 不合并并回填；
- Given 保护分支，Then 禁止直推；
- Given 合并，Then 清理 worktree。

## 13. 追溯与术语

| 需求 | 设计章节 |
|---|---|
| CODE-006 | 4/5.1/6 |
| CODE-007 | 5.2/5.3 |

术语：

- **worktree**：每任务独立工作区；
- **保护分支**：禁止直推的分支；
- **checks**：PR 的 CI/验证结果；
- **review**：人工评审意见。
