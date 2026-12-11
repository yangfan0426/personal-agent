# Host 插件

> 所属：插件 · [需求清单](../00-索引.md) · 条目：3 · 状态：设计稿
> 层级：L1 大模块 → L2 小模块 → L3 功能域 → L4 原子需求。

## 云端服务

### Host SDK

#### PLUG-001 Host 插件 SDK

- **层级**：L1 Host 插件 → L2 云端服务 → L3 Host SDK → L4 PLUG-001
- **实现方式**：底座
- **优先级 / 阶段 / 状态**：P0 / M2 / 未开始
- **依赖 / 冲突**：无
- **验证方法**：单元

**需求描述**：Host 插件需要稳定 API 与配置校验，否则插件无法跨版本复用。本需求要求 `definePlugin`、`configSchema`、`apply`、`ctx.effect`，卸载回滚。覆盖定义、配置、注册、副作用；不覆盖宿主（PLUG-002）。约束是 API 稳定、配置校验、可回滚。可观察结果是：插件可定义并卸载干净。

**功能列表**
- `definePlugin`
- `configSchema`
- `apply`
- `ctx.effect`

**流程**

```mermaid
flowchart TB
    A["definePlugin"] --> B["configSchema 校验"]
    B -->|"失败"| C["拒绝加载"]
    B -->|"成功"| D["apply 注册"]
    D --> E["ctx.effect"]
    E --> F{"卸载?"}
    F -->|"是"| G["按 effect 回滚"]
```

### Host 宿主

#### PLUG-002 Host 插件宿主

- **层级**：L1 Host 插件 → L2 云端服务 → L3 Host 宿主 → L4 PLUG-002
- **实现方式**：底座
- **优先级 / 阶段 / 状态**：P0 / M2 / 未开始
- **依赖 / 冲突**：PLUG-001
- **验证方法**：集成

**需求描述**：宿主需要安全加载/启停插件，失败不能拖垮其他插件。本需求要求 manifest、resolve、validate、`ctx.use`、state、disable/dispose。覆盖加载、校验、注册、状态、禁用；不覆盖 SDK（PLUG-001）。约束是失败隔离、状态可查、可回滚。可观察结果是：插件可启停，失败隔离。

**功能列表**
- manifest
- resolve
- validate
- `ctx.use`
- state
- disable/dispose

**流程**

```mermaid
flowchart TB
    A["manifest"] --> B["resolve"]
    B --> C["validate"]
    C -->|"失败"| D["隔离并提示"]
    C -->|"成功"| E["ctx.use 加载"]
    E --> F["记录 state"]
    F --> G{"禁用?"}
    G -->|"是"| H["dispose + effect 回滚"]
```

### 内置

#### PLUG-003 内置 Host 插件

- **层级**：L1 Host 插件 → L2 云端服务 → L3 内置 → L4 PLUG-003
- **实现方式**：插件（Host 插件）
- **优先级 / 阶段 / 状态**：P0 / M2 / 未开始
- **依赖 / 冲突**：PLUG-002
- **验证方法**：e2e

**需求描述**：内置插件让用户开箱即用，但单个失败不能阻塞启动。本需求要求内置 llm-mock/openai/calculator/time/guidelines、注册、预设可选、失败继续。覆盖内置、注册、预设、失败隔离；不覆盖安装（PLGM-002）。约束是失败不阻塞、注册可查、预设可选。可观察结果是：内置工具可用。

**功能列表**
- 内置插件
- 注册
- 预设可选

**流程**

```mermaid
flowchart TB
    A["启动"] --> B["加载内置插件"]
    B --> C{"单个失败?"}
    C -->|"是"| D["记录并继续"]
    C -->|"否"| E["注册"]
    D --> E
    E --> F["预设可选"]
```
