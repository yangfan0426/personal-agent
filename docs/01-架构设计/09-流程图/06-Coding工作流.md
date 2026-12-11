# 6. Coding 工作流

> 所属：[流程图索引](00-索引.md) · 模块：Coding / Git / PR · 配套图与文档见文末。

```mermaid
flowchart LR
    REPO["仓库接入"] --> IDX["代码索引 / 仓库地图"]
    IDX --> PLAN["Plan / Spec"]
    PLAN --> PG[("PG17：Plan / 任务 / 检查点")]
    PLAN --> APPROVE{"用户批准?"}
    APPROVE -->|"否"| PLAN
    APPROVE -->|"是"| WT["Worktree"]
    WT --> OBJ[("S3 / Ceph：worktree 快照")]
    WT --> EDIT["多文件编辑 / Diff"]
    EDIT --> VERIFY["测试 / Lint / 构建"]
    VERIFY -->|"失败"| FIX["修复"]
    FIX --> VERIFY
    VERIFY -->|"通过"| COMMIT["Commit"]
    COMMIT --> PG
    COMMIT --> PR["PR / Review"]
    PR --> PG
```

要点：

- Plan 未批准不写文件；每个 hunk 可接受/拒绝；
- 验证在沙箱中运行，失败可回填自修复；
- worktree 隔离并行任务；PR 的 checks/review 结果回到 Agent；
- Plan/任务/检查点写 PostgreSQL；worktree 快照/大产物写对象存储。

## 相关文档

- [Coding 需求](../../02_需求清单/02-服务端/10-Coding.md)
- [20. Agent 运行时与沙箱](../02-服务端/20-Agent运行时与沙箱.md)
