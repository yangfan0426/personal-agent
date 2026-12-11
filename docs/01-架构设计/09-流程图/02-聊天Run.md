# 2. 一次聊天 run

> 所属：[流程图索引](00-索引.md) · 模块：Chat / Gateway · 配套图与文档见文末。

```mermaid
sequenceDiagram
    autonumber
    participant C as Web / Android / Desktop
    participant EDGE as Edge
    participant G as Gateway
    participant N as NATS
    participant A as agent-service
    participant S as session-service
    participant L as LLM
    participant PG as PostgreSQL
    participant VK as Valkey
    participant OBJ as ObjectStore

    C->>EDGE: POST /api/sessions/{id}/messages
    EDGE->>G: /api
    G->>VK: 限流 / 会话缓存
    G->>N: pa.cmd.agent.run
    N->>A: run
    A->>S: append(user)
    S->>OBJ: 写 JSONL
    S->>PG: 写索引 + lease
    A->>PG: 续租
    A->>L: chat(messages, tools)
    L-->>A: delta / tool_calls
    A->>A: 工具执行（可多轮）
    A-->>N: pa.run.{runId}.events
    N-->>G: 订阅事件
    G-->>C: SSE delta / tool / done
    A->>S: append(assistant)
    S->>OBJ: 追加 assistant
    S->>PG: 更新索引
    A->>PG: UsageRecord

    Note over C,G: 客户端断开 → gateway 取消 run；已生成内容 partial 落盘
```

要点：

- gateway 先订阅 per-run subject，再下发 run，避免丢首帧；
- 会话日志在 run 前后追加，SSE 只是日志的实时投影；
- JSONL 写对象存储，索引/租约写 PostgreSQL；用量写 UsageRecord；
- 同一会话由租约保证串行，第二个请求返回 `409 SESSION_BUSY`。

## 相关文档

- [Chat 需求](../../02_需求清单/02-服务端/02-聊天.md)
- [20. Agent 运行时与沙箱](../02-服务端/20-Agent运行时与沙箱.md)
