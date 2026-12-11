# 编辑与 Diff 设计

> 状态：设计稿 · 负责人：Coding 组 · 关联需求：CODE-004、CODEU-003
> 上级：[总体设计](../01-总体设计.md) · Plan：[02-Plan与Spec设计](02-Plan与Spec设计.md) · 验证：[04-验证与终端设计](04-验证与终端设计.md)

## 1. 背景、目标与非目标

### 1.1 背景与问题

Agent 的一次改动常跨多个文件。如果整文件覆盖：

- 用户无法只接受其中一部分；
- 会悄悄丢掉用户未提交的改动；
- 冲突时直接覆盖，难以恢复。

**不做的后果**：用户不敢让 Agent 写代码；一次误覆盖可能丢工作。

### 1.2 目标与非目标

目标：

- 改动以 unified diff 表示，按文件/hunk 审阅；
- 可只接受部分 hunk，拒绝的不写入；
- 应用前校验 base，冲突不覆盖；
- 应用后可整体回滚。

非目标：

- 不生成 Plan（见 02）；
- 不做验证/提交（见 04/05）；
- 不做 IDE 级合并编辑器。

### 1.3 约束与假设

- 未批准 Plan 不得应用 patch；
- 每个 patch 绑定 `planId/runId/baseCommit`；
- hunk 接受/拒绝可逐个记录；
- 二进制/大文件不走内联 diff；
- 应用前必须能拿到编辑前快照。

## 2. 上下文与边界

| 外部系统/角色 | 关系 | 接口/协议 | 信任边界 |
|---|---|---|---|
| Agent | 生成 patch | 内部 API | 内部 |
| 用户 | 接受/拒绝 hunk | HTTPS | 项目写权限 |
| worktree | 应用/回滚 | 文件系统 | 隔离 |
| PG/S3 | patch/快照 | SQL/S3 | 内部 |

- 系统边界：本文负责“改动如何表示、审阅、应用、回滚”；不负责改什么；
- 数据边界：patch/快照元数据在 PG，快照内容在 S3；
- 信任边界：Agent 生成的 patch 不可信，需用户确认。

## 3. 方案决策

| 方案 | 核心思路 | 代价/风险 | 结论 |
|---|---|---|---|
| A 整文件覆盖 | 简单 | 不可审、丢改动 | 不采用 |
| B 统一 diff + hunk 接受（采用） | 可审/可拒 | 需 patch 管理 | **采用** |
| C 只展示不落地 | 安全 | 无法自动应用 | 不采用 |

- 选择理由：diff 是通用格式，hunk 是最小可审单元；
- 为什么不是 A：无法部分接受；
- 为什么不是 C：失去自动化价值；
- 新增问题与缓解：
  - base 漂移 → baseHash 校验 + 拒绝；
  - 大 diff 卡顿 → 分页/折叠；
  - 回滚快照丢失 → 持久化 + 校验。
- 验证指标：部分接受正确、冲突 100% 检测、回滚可恢复。

## 4. 总体方案

### 4.1 文字说明

**组成**：`PatchBuilder`（生成 diff）、`HunkSplitter`（拆分）、`PatchApplier`（应用）、`BaseChecker`（哈希/冲突）、`SnapshotStore`（回滚快照）。

**主路径**：Agent 在 worktree 产出改动 → PatchBuilder 生成 unified diff → 按文件/hunk 拆分 → 用户逐 hunk 接受/拒绝 → BaseChecker 校验 base → Applier 写入 worktree → 记录审计与快照。

**边界与失败点**：patch 只作用于 worktree，不直接改远端；应用是原子的（全部接受 hunk 或回滚）。失败点：base 不匹配（拒绝）、hunk 冲突（标记）、部分失败（回滚）、快照失败（不应用）。

### 4.2 架构图

```mermaid
flowchart TB
    A["Agent/改动"] --> PB["PatchBuilder"]
    PB --> HS["HunkSplitter"]
    HS --> U["用户审阅"]
    U --> PA["PatchApplier"]
    PA --> BC["BaseChecker"]
    BC --> WT["worktree"]
    PA --> SS["SnapshotStore"]
```

图后说明：

- 先拆分再展示，拒绝的 hunk 不进入应用集合；
- BaseChecker 在写前校验，防止覆盖他人改动；
- 快照在应用前生成，失败可回滚；
- 应用结果写审计，记录每个 hunk 的选择。

### 4.3 组件职责

| 组件 | 职责 | 输入/输出 | 不负责 |
|---|---|---|---|
| PatchBuilder | 生成 unified diff | 改动 → diff | 应用 |
| HunkSplitter | 拆文件/hunk | diff → hunk 列表 | 展示 |
| PatchApplier | 应用接受集合 | patch/hunks → 结果 | 冲突解决 |
| BaseChecker | 校验 base/哈希 | 文件/base → 通过/冲突 | 生成 patch |
| SnapshotStore | 应用前快照 | worktree → snapshot | 回滚策略 |

## 5. 关键流程

### 5.1 生成与展示

**触发**：Agent 完成一轮编辑。
**参与方**：PatchBuilder、HunkSplitter、前端。
**步骤**：

1. 收集 worktree 改动；
2. 生成 unified diff；
3. 按文件/hunk 拆分，标注新增/删除行；
4. 返回给前端展示统计；
5. 用户可逐 hunk 选择。

**分支**：二进制/大文件标记不可内联；无改动返回空。
**终态**：可审阅的 patch。

```mermaid
flowchart LR
    A["改动"] --> B["unified diff"]
    B --> C["拆分 hunk"]
    C --> D["展示/选择"]
```

### 5.2 应用

**触发**：用户确认接受部分/全部 hunk。
**参与方**：BaseChecker、SnapshotStore、PatchApplier。
**步骤**：

1. 校验 Plan 已批准；
2. 计算/校验 baseHash；
3. 创建应用前快照；
4. 按 hunk 顺序应用；
5. 任一步失败 → 回滚已应用 hunk；
6. 写审计与结果。

**分支**：base 不匹配 → 拒绝；hunk 冲突 → 标记不覆盖；快照失败 → 不应用。
**终态**：worktree 只含接受部分；或原样回滚。

```mermaid
sequenceDiagram
    participant U as 用户
    participant P as PatchApplier
    participant B as BaseChecker
    participant S as Snapshot
    U->>P: apply(selected)
    P->>B: check base
    B-->>P: ok
    P->>S: snapshot
    S-->>P: ok
    P->>P: apply hunks
    P-->>U: result
```

### 5.3 回滚与冲突

- 回滚到应用前快照，记录回滚审计；
- base 变化导致冲突：拒绝应用，要求重新生成；
- 部分 hunk 冲突：冲突 hunk 不写入，其余可应用（需用户确认）；
- 二进制冲突：下载/人工处理，不自动合并。

## 6. 接口与数据

### 6.1 接口

| 类型 | 名称 | 入参/出参 | 错误 |
|---|---|---|---|
| HTTP | `POST /api/coding/patches` | runId → patch | `PLAN_NOT_APPROVED` |
| HTTP | `POST /api/coding/patches/:id/apply` | hunks → result | `BASE_MISMATCH` |
| HTTP | `GET /api/coding/patches/:id/diff` | — → diff | — |
| HTTP | `POST /api/coding/patches/:id/rollback` | — → ok | `SNAPSHOT_MISSING` |

### 6.2 数据

| 数据 | 存储 | 键/索引 | 保留 |
|---|---|---|---|
| Patch | PG `patches` | id/run | 90 天 |
| 文件/hunk 状态 | PG `patch_files`/`patch_hunks` | patch/id | 90 天 |
| 快照 | S3 `patch_snapshots` | patchId | 30 天 |

## 7. 权限、安全与审计

- 应用需项目写权限，且 Plan 已批准；
- 每个 hunk 接受/拒绝写审计（actor/文件/行号）；
- 回滚写审计；
- 快照只对项目成员可读；
- 不执行 patch 中的脚本/命令。

## 8. 失败、降级与可观测性

| 场景 | 行为 | 错误码 | 告警 |
|---|---|---|---|
| base 不匹配 | 拒绝 | `BASE_MISMATCH` | 有 |
| hunk 冲突 | 标记，不覆盖 | `HUNK_CONFLICT` | 有 |
| 部分失败 | 回滚已应用 | `APPLY_ROLLBACK` | 有 |
| 快照失败 | 不应用 | `SNAPSHOT_FAILED` | 有 |
| 未批准 | 拒绝 | `PLAN_NOT_APPROVED` | 有 |

可观测性：指标 patch 大小、应用成功率、冲突率、回滚次数；日志 `patchId/file/hunk/status`。

## 9. 性能与质量场景

| 场景/指标 | 目标 | 验证 |
|---|---|---|
| 部分接受 | 只写接受 hunk | 集成 |
| base 检测 | 100% | 用例 |
| 回滚 | 恢复到快照 | 故障 |
| diff 渲染 | p95 ≤1s（1k 行） | 前端 |

## 10. 部署、发布与回滚

| 组件 | 副本/资源 | 网络 | 依赖 |
|---|---|---|---|
| coding-worker | 2+ | NATS 内网 | Git/PG/S3 |

- patch schema 只加不删；
- 回滚保留旧版本；已应用 patch 不回滚版本；
- 发布后验证：生成、接受、冲突、回滚。

## 11. 风险与开放问题

- base 漂移 → baseHash 校验；
- 大 diff → 分页/折叠；
- 快照丢失 → 持久化 + 校验；
- 二进制冲突 → 下载/人工；
- 开放问题：是否支持三向合并（v1 不做，Owner：Coding 组）。

## 12. 测试与验收

| 层级 | 覆盖 |
|---|---|
| 单元 | diff 解析、hunk 选择、哈希 |
| 集成 | 应用/回滚/冲突 |
| 安全 | 未批准、越权 |
| 故障 | base 变化、快照失败 |

验收：

- Given 两个 hunk，When 只接受一个，Then worktree 只含接受部分；
- Given base 已变，Then 拒绝并要求重新生成；
- Given 回滚，Then 恢复到编辑前；
- Given 未批准 Plan，Then 拒绝应用。

## 13. 追溯与术语

| 需求 | 设计章节 |
|---|---|
| CODE-004 | 4/5.2/6 |
| CODEU-003 | 5.1/5.3 |

术语：

- **hunk**：diff 的最小可审单元；
- **baseHash**：应用前文件内容哈希；
- **unified diff**：标准 diff 格式；
- **快照**：应用前工作区状态。
