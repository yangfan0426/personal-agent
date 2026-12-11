# 5. Agent 运行、工具与四端沙箱

> 所属：[流程图索引](00-索引.md) · 模块：Agent / 四端沙箱 · 配套图与文档见文末。

```mermaid
flowchart TB
    CHAT["Chat"] -->|"run"| AG["Agent Runtime"]
    AG --> CTX["Context Builder"]
    CTX --> GR["Guardrail / Policy"]
    GR -->|"deny"| AUD["Audit / Deny"]
    GR -->|"allow"| TD["Tool Dispatcher"]

    TD --> AP{"高风险?"}
    AP -->|"是"| USER["用户 / 桌面审批"]
    AP -->|"否"| SEL{"执行位置"}
    USER -->|"拒绝"| AUD
    USER -->|"批准"| SEL

    SEL -->|"Web / Android / Cloud"| CS["Cloud Sandbox"]
    SEL -->|"Desktop local"| DS["Desktop Sandbox"]
    CS --> RES["Tool Result"]
    DS --> RES
    RES --> AG
    AG -->|"events"| CHAT
    AG --> AUD
    AG --> PG[("PG17：审计 / 用量")]
    AUD --> PG
```

要点：

- Chat 只发起 run 和消费事件，不直接执行工具；
- Web/Android 的工具统一在 Cloud Sandbox；Desktop 本地工具在 workspace jail；
- 高风险工具先审批，拒绝写审计；批准后才选择执行位置；
- 审计与用量写 PostgreSQL；工具产物/文件走对象存储。

## 相关文档

- [20. Agent 运行时与沙箱](../02-服务端/20-Agent运行时与沙箱.md)
- [Agent 需求](../../02_需求清单/02-服务端/03-Agent.md)
