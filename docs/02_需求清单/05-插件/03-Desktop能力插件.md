# Desktop 能力插件

> 所属：插件 · [需求清单](../00-索引.md) · 条目：1 · 状态：设计稿
> 层级：L1 大模块 → L2 小模块 → L3 功能域 → L4 原子需求。

## Desktop

### 能力插件

#### PLUG-007 Desktop 能力插件

- **层级**：L1 Desktop 能力插件 → L2 Desktop → L3 能力插件 → L4 PLUG-007
- **实现方式**：插件（Desktop 能力插件）
- **优先级 / 阶段 / 状态**：P1 / M7 / 未开始
- **依赖 / 冲突**：DESK-010
- **验证方法**：安全

**需求描述**：Desktop 能力插件直接接触原生能力，必须签名+allowlist+IPC 校验。本需求要求 capabilities、签名、preload allowlist、IPC 校验、审计。覆盖声明、签名、allowlist、校验、审计；不覆盖外壳（DESK-001）。约束是签名有效、越权拒绝、审计。可观察结果是：能力受控，越权被拒。

**功能列表**
- capabilities 声明
- 签名随包
- preload allowlist
- IPC 校验
- 审计

**流程**

```mermaid
flowchart TB
    A["加载能力插件"] --> B{"签名有效?"}
    B -->|"否"| C["拒绝"]
    B -->|"是"| D["读取 capabilities"]
    D --> E["preload allowlist"]
    E --> F{"IPC 合法?"}
    F -->|"否"| G["拒绝并审计"]
    F -->|"是"| H["执行并审计"]
```
