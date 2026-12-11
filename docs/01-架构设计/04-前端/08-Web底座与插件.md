# 8. Web 底座与 UI 插件

> 所属：[架构设计](../00-索引.md) · 状态：设计稿，尚未实现。

## 8.1 组成

`apps/web` 从"聊天应用"变成**插件底座**：

- `packages/web-sdk`：`defineWebPlugin`、`SlotName`、`ViewRegistry`、
  `WebPluginManifest`、`ctx.slots/api/views/theme/locale`，带 `apiVersion`；
- `apps/web`：客户端 Cordis Context + 插槽渲染 + 视图路由 + ErrorBoundary +
  默认空/错误视图，不 import 任何聊天组件；
- `packages/web-plugins/chat`：注册 `chat` 视图、`app.sidebar`、
  `conversation.chat.node`、`conversation.composer.dock`；
- `packages/web-plugins/plugins-panel`：注册 `app.overlay`；
- 插件构建为独立 ESM，通过 import map 共享 `react` / `react-dom` /
  `@personal-agent/web-sdk`，避免双 React；
- `web-plugins.json`（静态，由边缘托管）声明 `{id, name, entry, order,
  slots, enabled, apiVersion}`；
- 无插件或 manifest 缺失时，底座显示默认视图并给出诊断，不白屏；
- **先登录再挂载**：未登录只渲染登录视图，不加载会话、插件或本地能力；Desktop
  共用同一门禁（本地模式也必须登录）。

插槽清单：`app.sidebar`、`app.overlay`、`chat.toolbar`、
`conversation.chat.node`、`conversation.composer.dock`、`settings.section`、
`shell.status`，并新增 `app.view` 用于注册顶层视图。

Web 与 Desktop 的 renderer 共用这套 shell 与 UI 插件；Android 是独立原生客户端，
不复用 DOM 与 UI 插件，但共享同一套 wire 契约（见 §9）。

## 8.2 插件模型与生命周期

```ts
// packages/web-plugins/chat/src/index.tsx
export default defineWebPlugin({
  name: '@personal-agent/web-plugin-chat',
  apiVersion: 1,
  inject: ['slots', 'views', 'api'],
  apply(ctx) {
    ctx.effect(() => ctx.views.register('chat', ChatView, { order: 10 }))
    ctx.effect(() => ctx.slots.register('app.sidebar', SessionList, { id: 'chat.sessions' }))
  },
})
```

生命周期：

```
读 manifest → 校验 apiVersion/entry → import(entry)
  → ctx.use(component) → apply 内 ctx.effect 注册 slots/views
  → 卸载/禁用 → ctx.fiber.dispose() → effect 回滚
```

规则：

- 插件只能通过宿主服务（`ctx.api/chat/theme/locale`）访问数据，不直接订阅 NATS；
- 注册必须包在 `ctx.effect` 里，保证禁用/热替换时无残留；
- 插件代码异常由 slot 级 ErrorBoundary 隔离，单条目崩溃不白屏；
- 不替换应用根、不写 `document.body`、不读取其他插件 DOM。

## 8.3 插槽契约

| 插槽 | props（只读） | 说明 |
|---|---|---|
| `app.view` | `{ active, navigate }` | 顶层视图，chat 注册为默认视图 |
| `app.sidebar` | `{ sessions, presets, selectedId }` | 侧栏扩展 |
| `app.overlay` | `{ open, close }` | 面板/弹窗 |
| `chat.toolbar` | `{ session }` | 会话级操作 |
| `conversation.chat.node` | `{ message, kind, live }` | 按 kind 替换消息渲染 |
| `conversation.composer.dock` | `{ session, send }` | 输入区扩展 |
| `settings.section` | `{ section }` | 设置分区 |
| `shell.status` | `{ stream, plugins }` | 状态区 |

排序：`order` 升序，相同 order 按 `id` 字典序；重复 `id` 拒绝后者并告警。
`conversation.chat.node` 找不到对应 `kind` 的注册时回退内置默认渲染器。

## 8.4 加载、安全与版本

- **加载**：同源 ESM `import(entry)`；import map 固定 react/react-dom/web-sdk；
  `entry` 404/非 ESM → 该插件 `error`，其他插件与默认视图不受影响；
- **安全**：插件与页面同源、受信执行，**没有沙箱**；CSP 禁止外部脚本；manifest 中
  的 `entry` 必须同源；不要把不可信第三方 bundle 放入 `web-plugins/`；
- **缓存**：插件包文件名带内容哈希，长缓存；`web-plugins.json` no-cache；
  升级发布新目录/新文件名，避免浏览器加载旧代码；
- **版本**：`apiVersion` 与 wire `wireVersion` 解耦；不兼容升级时保留旧版本静态
  资源一段时间，manifest 切换；回滚只需回退 manifest；
- **可观测**：加载失败、渲染异常、slot 崩溃上报 `pluginId + entry + error`，
  由前端日志/边缘日志收集。

## 8.5 测试与验收

- slot 注册/排序/重复 id/卸载（纯逻辑单测）；
- manifest 校验、entry 加载失败、apiVersion 不匹配；
- 同一页面只有一个 React 实例；插件禁用后 UI 无残留；
- 无插件时默认视图、聊天插件单独可用；
- Playwright 覆盖 chat 视图、工具卡片、插件面板与错误隔离。
