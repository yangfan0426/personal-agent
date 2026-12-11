# 7. Manager 跨项目编排

> 所属：[流程图索引](00-索引.md) · 模块：Manager / 项目 · 配套图与文档见文末。

```mermaid
sequenceDiagram
    autonumber
    participant U as 用户
    participant M as Manager
    participant AUTH as Scope / ACL
    participant S as 跨项目检索
    participant P as 项目/会话
    participant A as 项目 Agent
    participant PGR as PG Replica
    participant PG as PG Primary

    U->>M: 问“哪些项目卡住了？”
    M->>AUTH: 校验 ScopeGrant ∩ 用户 ACL
    AUTH-->>M: 授权项目
    M->>PGR: 跨项目检索 / 摘要（只读）
    PGR-->>M: 结果 + 引用
    M->>S: 补充检索（授权范围）
    S-->>M: 结果 + 引用
    M-->>U: 回答 + 引用

    U->>M: 移动会话 / 委派任务
    M->>P: 生成 preview
    P-->>M: 影响与权限
    M-->>U: 预览 + 审批
    U-->>M: 批准
    M->>P: 执行操作
    M->>PG: WorkItem / Scope / 审计
    M->>A: 委派子 run
    A-->>M: 结果
    M-->>U: 汇总
    M->>PG: 审计
```

要点：

- Manager 是 Agent 的账号级配置，不是新运行时；
- 权限取 `用户 ACL ∩ ScopeGrant ∩ 项目 ACL`；
- 写操作先 preview 再审批；委派不继承 Manager 高权限；
- 跨项目检索读副本，WorkItem/Scope/审计写主库。

## 相关文档

- [21. 管理 Agent 与跨项目编排](../02-服务端/21-管理Agent与跨项目编排.md)
- [Manager 服务端需求](../../02_需求清单/02-服务端/11-Manager.md)
- [跨项目授权](../../02_需求清单/06-账号与协同/05-跨项目授权.md)
