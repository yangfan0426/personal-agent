# 心跳与 Presence 设计

> 状态：设计稿 · 负责人：Account 组 · 关联需求：NODE-001、NODE-002、NODE-003、NODEU-001、NODEU-002
> 上级：[总体设计](../01-总体设计.md) · 配对：[02-配对与令牌设计](02-配对与令牌设计.md) · 调用：[04-调用与审批设计](04-调用与审批设计.md)

## 1. 背景、目标与非目标

### 1.1 背景与问题

Manager/调用方需要知道桌面节点是否在线。如果只看 WSS 连接状态：

- 半开连接（NAT 超时）仍显示在线；
- 节点卡死但 TCP 未断；
- 网络抖动导致频繁上下线。

**不做的后果**：调用打到离线节点；或状态频繁闪烁，用户无法判断。

### 1.2 目标与非目标

目标：

- 15s 心跳、45s 判离线；
- 状态变化发事件，可订阅；
- 重连退避，重复连接去重；
- 抖动不误判（迟滞）。

非目标：

- 不实现配对/令牌（见 02）；
- 不实现节点调用（见 04）；
- 不做网络质量探测。

### 1.3 约束与假设

- 心跳由客户端定时发，relay 维护 `last_seen`；
- 离线判定以 relay/DB 时间为准；
- 状态事件按账号隔离；
- 重复连接保留最新、踢旧；
- 抖动抑制：连续 2 次超时才离线。

## 2. 上下文与边界

| 外部系统/角色 | 关系 | 接口/协议 | 信任边界 |
|---|---|---|---|
| Desktop 节点 | 心跳/重连 | WSS | device token |
| relay | 维护状态/事件 | 内部 | 内部 |
| 前端/Manager | 订阅 presence | SSE/订阅 | 账号 |
| PG/Valkey | 状态 | SQL/KV | 内部 |

- 系统边界：本文负责“在线状态与心跳”；不负责节点能力调用；
- 数据边界：presence 在 relay 内存/PG，事件走 NATS；
- 信任边界：心跳只代表 device token 对应节点。

## 3. 方案决策

| 方案 | 核心思路 | 代价/风险 | 结论 |
|---|---|---|---|
| A 仅 WSS 连接状态 | 简单 | 半开连接误判 | 不采用 |
| B 应用层心跳（采用） | 准确、可判定僵死 | 需定时 | **采用** |
| C 高频心跳 | 实时 | 耗资源 | 不采用 |

- 选择理由：应用层心跳能发现“连接在但进程卡死”；
- 为什么不是 A：NAT/半开连接不可见；
- 为什么不是 C：15s 已足够，过高浪费；
- 新增问题与缓解：
  - 状态抖动 → 连续判定 + 迟滞；
  - 事件风暴 → 去重/合并；
  - 心跳丢失 → 重连 + 告警。
- 验证指标：离线检测 ≤45s、重连恢复、抖动不误判。

## 4. 总体方案

### 4.1 文字说明

**组成**：`HeartbeatHandler`（接收）、`PresenceService`（状态/事件）、`ReconnectPolicy`（退避）、`OfflineScanner`（扫描）。

**主路径**：节点每 15s 发心跳 → relay 更新 last_seen → 状态变化发 `pa.event.node.presence` → 45s 无心跳标 offline → 节点重连后恢复 online。

**边界与失败点**：心跳不代表能力可用，只代表存活。失败点：心跳丢失（离线）、重复连接（踢旧）、时钟偏移（以服务端为准）、事件风暴（合并）。

### 4.2 架构图

```mermaid
flowchart TB
    N["节点"] -->|"心跳 15s"| H["HeartbeatHandler"]
    H --> P["PresenceService"]
    P --> DB[("PG/Valkey")]
    P --> E["presence 事件"]
    O["OfflineScanner"] --> P
    N -->|"重连"| R["ReconnectPolicy"]
```

图后说明：

- 心跳只更新 last_seen，不触发业务；
- 状态变化才发事件，避免每 15s 一条；
- 扫描器按 last_seen 判定离线；
- 重连由客户端退避，服务端去重。

### 4.3 组件职责

| 组件 | 职责 | 输入/输出 | 不负责 |
|---|---|---|---|
| HeartbeatHandler | 接收/更新 | 心跳 → last_seen | 状态判定 |
| PresenceService | 状态/事件 | last_seen → online/offline | 连接管理 |
| ReconnectPolicy | 退避/去重 | 失败 → 延迟 | 状态 |
| OfflineScanner | 扫描过期 | last_seen → offline | 重连 |

## 5. 关键流程

### 5.1 心跳

**触发**：节点连接后定时。
**参与方**：节点、HeartbeatHandler、PresenceService。
**步骤**：

1. 节点每 15s 发心跳（seq/能力摘要）；
2. relay 更新 last_seen；
3. 若之前 offline，置 online 并发事件；
4. 返回 ack（可选）。

**分支**：心跳迟到 → 不立即离线；非法 token → 断开。
**终态**：状态在线。

```mermaid
sequenceDiagram
    participant N as 节点
    participant H as Heartbeat
    participant P as Presence
    N->>H: heartbeat(seq)
    H->>P: update(last_seen)
    P-->>N: ok
```

### 5.2 离线判定

**触发**：OfflineScanner 周期扫描。
**参与方**：OfflineScanner、PresenceService。
**步骤**：

1. 扫描 `last_seen < now-45s`；
2. 连续 2 次超时才标 offline（迟滞）；
3. 置 offline 并发事件；
4. 通知调用方/UI；
5. 节点重连后恢复。

**分支**：抖动 → 不误判；长时间离线 → 告警。
**终态**：状态离线，事件可订阅。

```mermaid
flowchart LR
    A["last_seen"] --> B{"超 45s?"}
    B -->|"否"| C["在线"]
    B -->|"是"| D{"连续 2 次?"}
    D -->|"否"| C
    D -->|"是"| E["离线+事件"]
```

### 5.3 重连与重复连接

- 客户端指数退避（1s→2s→…→60s）；
- 同一 nodeId 新连接保留最新、踢旧；
- 重连成功发 online；
- 旧连接关闭不触发 offline（若新连接已在线）；
- 事件去重，避免抖动风暴。

## 6. 接口与数据

### 6.1 接口

| 类型 | 名称 | 入参/出参 | 错误 |
|---|---|---|---|
| WSS | `heartbeat` | nodeId/seq → ack | `UNAUTHORIZED` |
| 事件 | `pa.event.node.presence` | nodeId/status/ts | — |
| HTTP | `GET /api/nodes` | — → 状态列表 | — |

### 6.2 数据

| 数据 | 存储 | 键/索引 | 保留 |
|---|---|---|---|
| Presence | PG `node_presence` | nodeId | 随设备 |
| 事件 | NATS/日志 | nodeId/ts | 7 天 |

## 7. 权限、安全与审计

- 心跳只认 device token 对应 nodeId；
- 上下线事件按账号隔离；
- 异常断连/重连可观测；
- 节点不能伪造其他 nodeId；
- 事件不含业务数据。

## 8. 失败、降级与可观测性

| 场景 | 行为 | 错误码 | 告警 |
|---|---|---|---|
| 心跳丢失 | 45s 后离线 | `NODE_OFFLINE` | 有 |
| 重复连接 | 踢旧 | `DUPLICATE_CONN` | 无 |
| 时钟漂移 | 以服务端为准 | — | 有 |
| 长时间离线 | 事件+通知 | — | 有 |
| 事件风暴 | 去重/合并 | — | 有 |

可观测性：指标在线节点、心跳延迟、离线次数、重连次数；日志 `nodeId/status`。

## 9. 性能与质量场景

| 场景/指标 | 目标 | 验证 |
|---|---|---|
| 离线检测 | ≤45s | 故障 |
| 抖动 | 不误判 | 用例 |
| 心跳处理 | p95 ≤10ms | 压测 |
| 事件 | 可达/去重 | 集成 |

## 10. 部署、发布与回滚

| 组件 | 副本/资源 | 网络 | 依赖 |
|---|---|---|---|
| account-service | 2+ | NATS 内网 | PG |
| relay | 2+ | 公网 WSS | account-service |

- 心跳协议/阈值可配置；
- 回滚保留旧版本；状态事件只加不删；
- 发布后验证：心跳、离线、重连、事件。

## 11. 风险与开放问题

- 心跳风暴 → 限频/合并；
- 状态抖动 → 连续判定 + 迟滞；
- last_seen 过期 → 定期扫描；
- 时钟偏移 → 服务端时间；
- 开放问题：是否支持节点负载上报（v1 只报存活，Owner：Account 组）。

## 12. 测试与验收

| 层级 | 覆盖 |
|---|---|
| 单元 | 状态判定、退避 |
| 集成 | 心跳/离线/重连 |
| 故障 | 半开连接、重复连接 |
| 性能 | 1k 节点心跳 |

验收：

- Given 在线节点，Then 15s 更新；
- Given 45s 无心跳，Then offline；
- Given 重连，Then online 且不重复；
- Given 抖动，Then 不误判。

## 13. 追溯与术语

| 需求 | 设计章节 |
|---|---|
| NODE-001 | 4/5.1 |
| NODE-002 | 4/5.2/5.3 |
| NODE-003 | 5.2/6 |
| NODEU-001 | 6/9 |
| NODEU-002 | 5.3/8 |

术语：

- **lastSeen**：最后一次心跳时间；
- **presence**：节点在线状态；
- **退避**：重连间隔递增；
- **迟滞**：防抖的状态判定。
