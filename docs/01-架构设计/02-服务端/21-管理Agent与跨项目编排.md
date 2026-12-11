# 21. 管理 Agent 与跨项目编排

> 所属：[架构设计](../00-索引.md) · 状态：设计稿，尚未实现。
> 需求见 [Manager（前端）](../../02_需求清单/01-前端/10-Manager.md)、
> [Manager（服务端）](../../02_需求清单/02-服务端/11-Manager.md)、
> [跨项目授权](../../02_需求清单/06-账号与协同/05-跨项目授权.md)。
> 流程图见 [Manager 跨项目](../09-流程图/07-Manager跨项目.md)。

管理 Agent（Manager）不是新的运行时，而是 Agent 的一个**账号级配置**：它拥有跨项目/
跨会话的检索、摘要、任务、操作与委派工具。它解决的问题是：项目多、会话多、信息
分散，用户需要一个统一入口做“盘点、决策、跟进、委派”。

## 21.1 定位

| 维度 | Manager | 项目 Agent | Chat |
|---|---|---|---|
| 作用域 | 账号（授权项目） | 单项目/单会话 | 单会话 |
| 主要动作 | 检索/摘要/任务/移动/委派 | 执行项目任务 | 消息/SSE |
| 默认权限 | 只读；写操作审批 | 项目 ACL | 会话 ACL |
| 输出 | 带引用的汇总/行动 | 代码/文档/工具结果 | 对话流 |

Manager 复用 Agent 的循环、工具、沙箱、审批与审计，不复制执行引擎。

## 21.2 权限：三层交集

```
用户 ACL ∩ Manager ScopeGrant ∩ 项目 ACL
```

- `ScopeGrant`：`projects.read`、`sessions.read`、`sessions.write`、
  `tasks.write`、`manager.delegate`，可限定项目与到期时间；
- 默认只读；写操作（移动/归档/任务修改）必须预览 + 审批；
- 委派给项目 Agent 时，使用项目 Agent 自己的权限，不继承 Manager 的更高权限；
- 跨账号一律 404；越权写 403 并审计。

## 21.3 工具

| 工具 | 作用 |
|---|---|
| `projects.list/get` | 项目盘点 |
| `sessions.search/list` | 跨会话检索 |
| `sessions.summarize` | 会话/多会话摘要 |
| `tasks.extract/create/update` | 任务提取与跟踪 |
| `manager.action.preview/apply` | 移动/链接/归档，先预览后执行 |
| `manager.delegate` | 委派项目 Agent，回收结果 |
| `digest.generate` | 每日/每周摘要 |
| `links.create` | 会话/决策/任务之间的关联 |

所有工具返回**引用**（项目/会话/消息 ID），回答必须可溯源。

## 21.4 数据模型

| 实体 | 关键字段 |
|---|---|
| `ScopeGrant` | grantId, accountId, projectIds, scopes, expiresAt |
| `WorkItem` | taskId, projectId, sourceSessionId, title, due, status |
| `Link` | fromType/fromId, toType/toId, reason |
| `Digest` | digestId, range, items, citations, channels |
| `Delegation` | delegationId, projectId, agentId, childRunId, result |

WorkItem/Link/Digest 存 `manager-store`（或 project-service 的扩展表），不与会话日志混写。

## 21.5 典型流程

**每日简报**：调度 → 拉取授权项目/会话 → 摘要 → 提取任务/风险 → 生成 Digest →
推送；用户点开引用回到原会话。

**跨项目提问**：“哪些项目卡住了？” → 全局检索 → 按项目聚合 → 回答带引用 →
用户可下钻或委派。

**跨项目操作**：“把 A 的结论同步到 B” → 生成 preview（目标/影响/权限）→ 用户批准 →
事务执行 → 审计。

**委派**：选择项目/Agent → 创建子 run → 等待/异步 → 汇总结果 → 通知；失败可重试/改派。

## 21.6 安全

- 项目内容、工具输出一律标记不可信；Manager 不能因内容而扩大 scope；
- 摘要必须保留引用，禁止把 A 项目内容无提示地写入 B；
- 跨项目写操作必须审批，且显示源/目标/影响；
- 委派不继承 Manager 的高权限，使用项目 Agent 的 ACL；
- 审计记录 actor/scope/target/action/result/reason。

## 21.7 失败与性能

| 失败 | 处理 |
|---|---|
| 项目无权限 | 404，不泄露存在性 |
| 检索超时 | 返回已得结果 + 标记不完整 |
| 摘要过长 | 分块 + 合并，保留引用 |
| 并发写冲突 | 409，preview 失效，重新生成 |
| 委派超时 | 标记失败，可重试/改派 |
| 调度重复 | 幂等键去重 |

性能目标：首页 p95 < 2s；跨项目检索 p95 < 3s；每日摘要异步生成。

## 21.8 相关文档

- [20. Agent 运行时与沙箱](20-Agent运行时与沙箱.md)
- [4. 服务边界与数据](04-服务边界与数据.md)
- [19. 账号、设备与跨端调用](../08-协同/19-账号设备与跨端调用.md)
- [Manager 前端需求](../../02_需求清单/01-前端/10-Manager.md)
- [Manager 服务端需求](../../02_需求清单/02-服务端/11-Manager.md)
- [跨项目授权需求](../../02_需求清单/06-账号与协同/05-跨项目授权.md)
