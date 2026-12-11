# 7. 边缘层：Nginx（流量、鉴权、上游）

> 所属：[架构设计](../00-索引.md) · 状态：设计稿，尚未实现。
> 请求路由图见 [Nginx 路由图](../09-流程图/11-Nginx路由.md)。

> 本节是边缘层的完整设计：职责、路由、鉴权、上游、分流、SSE、限流、静态分发、
> 健康检查与测试。Nginx 只做流量、鉴权、上游数据；业务在 Nest 微服务。

## 7.1 边缘负责什么

| 能力 | 实现位置 | 说明 |
|---|---|---|
| TLS 终止 | Nginx | 本地可用自签证书 |
| 静态资源 | Nginx `root`/`alias` | shell 与 Web 插件包 |
| 路由 | Nginx `location` + `map` | 静态 / API / SSE / 管理面 |
| 鉴权 | `auth_request` 或 JWT/Lua | 校验 token/签名/过期，注入 `X-Account-Id`/`X-Roles`；剥离客户端伪造头 |
| 上游数据 | `upstream` + peers/健康检查 | 权重、健康、失败摘除、重试策略 |
| HTTP 分流 | `upstream` 权重 + `map`/header | 稳定/金丝雀；Lua 仅辅助，不承载业务 |
| 限流 | `limit_req` / `limit_conn` | 按 IP/账号；超限 429/503 |
| SSE | 专用 location | 关闭缓冲/缓存/gzip，长超时 |
| 降级 | Nginx `return`/静态页 | 维护页、维护 JSON、上游不可用时兜底 |
| 观测 | access log + 指标 | variant、upstream、耗时、鉴权结果 |
| 管理面 | 仅权重/健康 | 运行期调整上游；不提供业务管理 |

明确边界：**边缘只做 HTTP 流量、鉴权、上游数据**；业务校验、租户数据、Agent 循环
在 Nest 微服务；NATS 层负载均衡由 Nest 微服务 queue group 完成。两者互补，不要用
Nginx 路由 NATS subject，也不要把业务规则写进 Lua。

## 7.2 文件布局

```
edge/
├─ nginx.conf                 # 主配置：http/upstream/lua_package_path
├─ conf.d/
│  └─ pa.conf                 # server/location 路由
├─ lua/
│  └─ pa/
│     ├─ init.lua             # init_by_lua：默认权重、peer 表、共享字典
│     ├─ worker.lua           # init_worker：可选主动健康探测定时器
│     ├─ config.lua           # 静态配置（peer 列表、开关）
│     ├─ split_core.lua       # 纯函数：哈希/权重/变体选择（可单测）
│     ├─ split.lua            # access 阶段：写 ngx.ctx.pa_variant
│     ├─ balancer.lua         # balancer 阶段：选 peer
│     ├─ ratelimit.lua        # 可选：令牌桶
│     ├─ admin.lua            # /__pa/split 管理面
│     ├─ health.lua           # /healthz 聚合
│     └─ log.lua              # log 阶段：指标/审计
├─ certs/                     # 本地开发自签证书（gitignore）
└─ specs/                     # busted 单测
```

`nginx.conf` 关键片段：

```nginx
load_module modules/ngx_http_lua_module.so;   # OpenResty 内置，可省略

# env 指令属于 main context（必须放在 http 之外）
env EDGE_ADMIN_TOKEN;

http {
  lua_package_path "$prefix/lua/?.lua;;";

  lua_shared_dict pa_state  1m;   # 权重、peer 表、计数器
  lua_shared_dict pa_rl    10m;   # 限流桶

  init_by_lua_file  lua/pa/init.lua;
  init_worker_by_lua_file lua/pa/worker.lua;

  limit_req_zone $binary_remote_addr zone=pa_api:10m rate=20r/s;
  log_format pa '$remote_addr "$request" $status $request_time '
                'variant=$pa_variant upstream=$pa_upstream rid=$request_id';

  upstream gateway_pool {
    zone gateway_pool 64k;
    server 127.0.0.1:3101;
    server 127.0.0.1:3111;
    balancer_by_lua_block { require("pa.balancer").balance() }
    keepalive 64;
  }
}
```

> `balancer_by_lua_block` 在 upstream 内，`access_by_lua_file` 先写
> `ngx.ctx.pa_variant`，balancer 再按变体选 peer；两者通过 `ngx.ctx` 传递，
> 不要依赖 `ngx.var` 跨阶段。

## 7.3 路由表

```nginx
server {
  listen 8080;
  listen 443 ssl;   # 生产启用
  server_name _;

  set $pa_variant "stable";
  set $pa_upstream "";

  # 1) SSE：必须独立 location，且不能有 content_by_lua
  location ~ ^/api/sessions/[^/]+/messages$ {
    access_by_lua_file lua/pa/split.lua;
    limit_req zone=pa_api burst=40 nodelay;

    proxy_http_version 1.1;
    proxy_set_header Connection "";
    proxy_set_header Host $host;
    proxy_set_header X-Request-Id $request_id;
    proxy_set_header X-PA-Variant $pa_variant;
    proxy_pass http://gateway_pool;

    proxy_buffering off;
    proxy_cache off;
    proxy_read_timeout 3600s;
    proxy_send_timeout 3600s;
    gzip off;
    chunked_transfer_encoding on;
    add_header X-Accel-Buffering no always;
  }

  # 2) 普通 API
  location /api/ {
    access_by_lua_file lua/pa/split.lua;
    limit_req zone=pa_api burst=80 nodelay;

    proxy_http_version 1.1;
    proxy_set_header Connection "";
    proxy_set_header Host $host;
    proxy_set_header X-Request-Id $request_id;
    proxy_set_header X-PA-Variant $pa_variant;
    proxy_pass http://gateway_pool;
    proxy_read_timeout 60s;
  }

  # 3) Web 插件包：内容不变，长缓存
  location /web-plugins/ {
    alias /srv/personal-agent/apps/web/dist/web-plugins/;
    add_header Cache-Control "public, max-age=31536000, immutable";
  }

  # 4) 插件清单：必须可快速更新
  location = /web-plugins.json {
    alias /srv/personal-agent/apps/web/dist/web-plugins.json;
    add_header Cache-Control "no-cache";
  }

  # 5) shell：SPA fallback
  location / {
    root /srv/personal-agent/apps/web/dist;
    try_files $uri /index.html;
    add_header Cache-Control "no-cache";
  }

  # 6) 管理面：只允许内网/本机
  location = /__pa/split {
    allow 127.0.0.1;
    deny all;
    content_by_lua_file lua/pa/admin.lua;
  }

  location = /healthz {
    content_by_lua_file lua/pa/health.lua;
  }
}
```

注意：

- SSE 与普通 API **必须分开**：SSE 依赖 `proxy_buffering off` 与长超时，普通 API
  需要短超时和快速失败；
- SSE 禁止 `content_by_lua*` 自己实现（会失去 proxy 的流式/背压/取消语义），
  只用 Lua 做 `access`/`log`；
- 静态资源与 API 同源，不需要 CORS；如未来分离域名，再在边缘加 CORS。

## 7.4 分流设计

### 7.4.1 分流维度

| 维度 | 用法 | 优先级 |
|---|---|---|
| 请求头 `X-PA-Variant` | 测试/运维强制指定 | 最高（仅内网可信） || Cookie `pa_variant` | 用户粘性灰度 | 高 |
| 用户标识（未来 `X-PA-User`） | 按用户哈希 | 中 |
| 客户端 IP | 默认稳定分流 | 低 |

> `X-PA-Variant` 只应作为内网测试/运维开关：公网入口应忽略来自非内网地址的该头，
> 或要求额外的 `X-PA-Debug-Token`，避免外部用户自行指定金丝雀。

### 7.4.2 算法

1. 读取显式变体（header/cookie），合法则直接使用；
2. 否则 `key = user_id or remote_addr`，`bucket = crc32(key) % 10000`；
3. `bucket < canary_weight * 100` → `canary`，否则 `stable`；
4. 变体写入 `ngx.ctx.pa_variant`，同时设置 `$pa_variant` 供日志与上游头；
5. balancer 在该变体的 peer 列表中做 round-robin（计数器放共享字典）。

权重更新是原子的：管理面写共享字典，`access` 每请求读取，无需 reload。

### 7.4.3 粘性

- Cookie 方式：命中 canary 后由 gateway 设置 `Set-Cookie: pa_variant=canary`，
  后续请求保持；
- 无 cookie 时是"按请求哈希"，同一 IP 稳定落在同一变体，但不是会话级粘性；
- **SSE 不依赖 Nginx 粘性**：run 事件走 per-run NATS subject，只有发起请求的
  gateway 实例订阅，所以 gateway 可以自由轮询。

### 7.4.4 后端金丝雀（可选）

Lua 设置 `X-PA-Variant`，gateway 把 `variant` 放进 NATS 信封；agent/session 按
`pa.<variant>.rpc.*` 订阅新版本 worker。v1 默认只分流 gateway，agent/session 共用
worker，降低复杂度。

## 7.5 Lua 辅助模型（仅流量/鉴权/上游）

每个 Lua 模块是一个“辅助插件”，只服务边缘职责；禁止写业务规则、查业务库或调用模型：

| 阶段 | 文件 | 职责 | 约束 |
|---|---|---|---|
| `init_by_lua_file` | `init.lua` | 默认权重、加载 `config.lua` 的 peer 表 | 不能调 cosocket |
| `init_worker_by_lua_file` | `worker.lua` | 可选的主动健康探测定时器 | 可起 timer |
| `access_by_lua_file` | `split.lua` / `ratelimit.lua` | 选变体、限流 | 无阻塞 IO |
| `balancer_by_lua_block` | `balancer.lua` | `set_current_peer` + 重试 | 不能 `ngx.sleep`/cosocket |
| `log_by_lua_file` | `log.lua` | 指标/审计 | 不能影响响应 |
| `content_by_lua_file` | `admin.lua` / `health.lua` | 管理面/健康检查 | 仅小 JSON，不代理 SSE |

### 7.5.1 变体选择（`split.lua`）

```lua
-- lua/pa/split.lua
local core = require("pa.split_core")
local state = ngx.shared.pa_state

local header = ngx.req.get_headers()["x-pa-variant"]
local cookie = ngx.var.cookie_pa_variant
local variant = core.pick(header, cookie, ngx.var.binary_remote_addr, {
  canary_weight = tonumber(state:get("canary_weight")) or 0,
})

ngx.ctx.pa_variant = variant
ngx.var.pa_variant = variant
```

`split_core.lua` 是纯函数（不依赖 `ngx`），便于 `busted` 单测：

```lua
local M = {}

-- hash 由调用方传入（生产是 ngx.crc32_short(key)，测试可注入固定值）
function M.pick(header, cookie, hash, opts)
  if header == "canary" or header == "stable" then return header end
  if cookie == "canary" or cookie == "stable" then return cookie end
  local weight = opts.canary_weight or 0
  if weight <= 0 then return "stable" end
  if weight >= 100 then return "canary" end
  local bucket = hash % 10000
  return bucket < weight * 100 and "canary" or "stable"
end

return M
```

`split.lua` 负责取 `ngx` 上下文并把哈希传进去：

```lua
local core = require("pa.split_core")
local variant = core.pick(header, cookie,
  ngx.crc32_short(ngx.var.binary_remote_addr or "0.0.0.0"),
  { canary_weight = tonumber(state:get("canary_weight")) or 0 })
```

### 7.5.2 选 peer（`balancer.lua`）

```lua
-- lua/pa/balancer.lua
local state = ngx.shared.pa_state

local function peers_for(variant)
  local raw = state:get("peers:" .. variant)
  return raw and require("cjson").decode(raw) or {}
end

function _M.balance()
  local variant = (ngx.ctx and ngx.ctx.pa_variant) or "stable"
  local peers = peers_for(variant)
  if #peers == 0 then
    -- balancer 阶段不调用 ngx.exit；不设置 peer 时 Nginx 返回 502
    ngx.log(ngx.ERR, "no peers for variant ", variant)
    return
  end
  local idx = state:incr("rr:" .. variant, 1, 0) % #peers + 1
  local peer = peers[idx]
  ngx.balancer.set_current_peer(peer.host, peer.port)
  ngx.balancer.set_more_tries(1)
end

return _M
```

失败重试：`balancer_by_lua` 内可用 `ngx.balancer.get_last_failure()` 判断上一次
连接失败，换下一个 peer；v1 做一次重试即可。

### 7.5.3 管理面（`admin.lua`）

```lua
-- POST /__pa/split  {"canary": 5}
local cjson = require("cjson")
local state = ngx.shared.pa_state

local token = ngx.req.get_headers()["x-pa-admin-token"]
if token ~= os.getenv("EDGE_ADMIN_TOKEN") then
  return ngx.exit(403)
end

ngx.req.read_body()
local body = cjson.decode(ngx.req.get_body_data() or "{}")
local canary = tonumber(body.canary)
if not canary or canary < 0 or canary > 100 then
  return ngx.exit(400)
end

state:set("canary_weight", canary)
ngx.say(cjson.encode({ ok = true, canary = canary }))
```

- `allow 127.0.0.1; deny all;` 之外再加 token 双保险；
- 权重变更立即生效，不 reload；
- 若要持久化，管理面写 `state/split.json`（`io.open`，低频），`init.lua` 启动时读取；
  不接受"只改内存、重启丢失"作为生产默认。

## 7.6 SSE 专项

SSE 是边缘最容易出问题的地方，固定以下规则：

| 配置 | 值 | 原因 |
|---|---|---|
| `proxy_buffering` | `off` | 否则 token 被攒到缓冲区 |
| `proxy_cache` | `off` | 不缓存流 |
| `gzip` | `off` | 压缩会引入缓冲 |
| `proxy_http_version` | `1.1` | 支持 chunked/keepalive |
| `proxy_set_header Connection` | `""` | 清除逐跳头 |
| `proxy_read_timeout` | `3600s` | 长连接 |
| `proxy_send_timeout` | `3600s` | 同上 |
| `add_header X-Accel-Buffering` | `no` | 双保险 |
| `limit_conn` | 可选 | 限制单 IP 并发流 |

客户端断开时，Nginx 关闭上游连接，gateway 的 `req.on('close')` 触发 cancel，
agent abort 并落盘 partial。不要在 Lua 里手动读/写 SSE body。

## 7.7 限流与降级

- `limit_req_zone $binary_remote_addr zone=pa_api:10m rate=20r/s` + `burst`；
- SSE 使用更严格的 `limit_conn`（单 IP 并发流上限），避免连接耗尽；
- 需要按 API key 限流时，用 Lua 令牌桶（共享字典 `pa_rl` + `incr` + 时间窗），
  注意 `resty.lock` 只在需要精确计数时使用；
- 降级：
  - gateway 全部不可用 → Lua 返回 503 JSON（仅普通 API），SSE 返回 503 并关闭；
  - 维护模式 → `state:get("maintenance")` 为 true 时统一返回 503 + `Retry-After`；
  - 不要用 `content_by_lua` 伪造 SSE。

## 7.8 静态资源与 Web 插件分发

- shell：`/` → `apps/web/dist`，`try_files` 回退 `index.html`，`no-cache`；
- 插件包：`/web-plugins/<id>/index.js`，内容哈希文件名 + `immutable` 长缓存；
- 清单：`/web-plugins.json`，`no-cache`，包含 `apiVersion`、`entry`、`order`；
- 禁止把插件包放在可变路径；升级通过新文件名/新目录完成，避免浏览器缓存旧代码。

## 7.9 健康检查与故障切换

- Nginx 被动检查：upstream `max_fails=3 fail_timeout=10s`；配合 balancer 的
  一次重试，单实例故障时自动切换；
- gateway 提供 `/healthz`（进程）与 `/readyz`（NATS + 下游 RPC）；边缘可定时探测
  并在共享字典标记 peer 健康（`lua-resty-healthcheck`，第二阶段）；
- 边缘 `/healthz` 返回：variant 权重、各 peer 最近状态、NATS 可达性（由 gateway
  readyz 聚合，Lua 不直接连 NATS）；
- 不要在 Lua 里做同步 HTTP 健康检查（阻塞请求）；只做定时器 + 共享字典。

## 7.10 配置与运行

```sh
# 配置检查
openresty -t -p edge/ -c nginx.conf

# 启动 / reload
openresty -p edge/ -c nginx.conf
openresty -p edge/ -c nginx.conf -s reload

# 调整金丝雀权重
curl -X POST http://127.0.0.1:8080/__pa/split \
  -H "x-pa-admin-token: $EDGE_ADMIN_TOKEN" \
  -d '{"canary":10}'
```

Lua 代码修改后需要 `reload` 才加载新模块；共享字典中的权重/peer 状态会在 reload
后保留（修改字典大小需要重启）。生产使用镜像化 OpenResty，配置与 Lua 随镜像发布。

## 7.11 无边缘开发模式

没有 OpenResty 时：

- `pnpm dev`：Vite `/api` 直接代理到 gateway（3101），跳过边缘；
- NATS 仍必须运行（`nats-server` 或 `docker compose up nats`）；
- SSE 的缓冲问题在无边缘模式下不存在，但不能用它验证线上配置；
- 边缘相关改动必须在 Docker/WSL 中跑一次全链路冒烟。

## 7.12 测试与验收

- `openresty -t` 配置语法；
- `busted edge/specs` 覆盖 `split_core`（边界 0/100、显式 header、cookie、IP 哈希）；
- `curl -H 'X-PA-Variant: canary'` 检查响应头 `X-PA-Upstream`（由 Lua 设置）与
  gateway 日志中的 variant；
- 权重分布：1 万次请求统计 canary 命中率，允许 ±2% 偏差；
- SSE：`curl -N` 经边缘验证首字节延迟、无缓冲、中断后 agent 收到 cancel；
- 管理面：无 token / 非本机访问必须 403；权重非法值 400；
- reload：存量 SSE 不被切断（旧 worker 排空），新请求使用新权重。

## 7.13 已知边界

- 边缘只理解 HTTP，不理解 NATS；后端灰度需要 gateway/agent 的 subject 配合；
- 不做动态服务发现（peer 表来自配置/管理面）；
- 边缘做 token 校验与身份透传；细粒度权限/业务校验在服务，不查业务库；
- 不代理 WebSocket（当前只有 SSE）；
- 证书生命周期见 §7.14；本地开发用自签。

## 7.14 证书、发布与配置治理

配置来源：

| 文件/来源 | 用途 | 生效方式 |
|---|---|---|
| `nginx.conf` / `conf.d/pa.conf` | 路由、upstream、SSE、限流 | `openresty -t` + reload |
| `peers.json` | gateway peer 列表与变体 | 启动加载；管理面更新共享字典 |
| `split.json` | 默认权重与灰度开关 | 启动加载；管理面热更新 |
| `client-config.json` | 最低版本、特性 | 与 gateway 共用；启动/定期刷新 |
| `EDGE_ADMIN_TOKEN` | 管理面鉴权 | 环境变量，重载生效 |

证书：

- TLS 1.2+，禁用弱套件；生产用 ACME/企业 CA，本地自签；
- HSTS 仅 HTTPS 生产开启；证书与私钥只读挂载，权限 0400；
- 续期后 `openresty -s reload`，不中断存量连接；到期前 30 天告警；
- 证书/配置变更走版本化镜像或配置仓库，禁止手工改生产容器内文件。

发布：

- 配置先 `openresty -t`，再灰度到一台 edge，验证 SSE/普通 API/管理面；
- Lua 代码变更需要 reload 才加载新模块；共享字典权重在 reload 后保留；
- 回滚 = 切回上一镜像/配置 + reload；保留旧版本至少一个发布周期。

## 7.15 容量与安全

容量：

| 项 | 建议 |
|---|---|
| `worker_processes` | `auto`（按 CPU） |
| upstream `keepalive` | 64（按 QPS 调） |
| 共享字典 | `pa_state` 1–10MB、`pa_rl` 按 IP 规模 |
| SSE 并发 | 单 edge 以 2k–5k 连接为设计上限，前置 LB 可再加 |
| 限流 | `/api` 20 r/s/IP，SSE 另设并发连接上限 |
| 缓冲区 | 普通 API 默认；SSE 关闭缓冲，避免大 body 内存 |

安全：

- 管理面 `allow 127.0.0.1 + token` 双保险；公网不暴露 `/__pa/*`；
- 只信任边缘写入的 `X-PA-*` 头；客户端传入的同名头在 access 阶段覆盖；
- 请求体大小限制、超时、方法白名单；禁止 TRACE；
- Lua 不做 JWT 校验（留给 gateway），避免自研密码学；
- 日志不记录 Authorization/Cookie；管理面操作单独审计。
