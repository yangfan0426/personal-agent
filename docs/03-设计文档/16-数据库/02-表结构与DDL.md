# 表结构与 DDL

> 状态：设计稿 · 负责人：Data 组 · 关联需求：DB-001..005、DB-013
> 上级：[数据库设计索引](00-索引.md) · 关系：[01-ER图](01-ER图.md) · 索引：[03-索引与查询](03-索引与查询.md)

## 1. 目的与范围

本文是字段级权威定义：表、类型、约束、软删、版本、RLS。字段语义与关系以 [01-ER图](01-ER图.md) 为总览，本文负责“怎么建”。

不在本文：索引调优（见 03）、分片/主从（见 04）、迁移/备份（见 05）。

## 2. 上下文与边界

| 外部系统/角色 | 关系 | 接口/协议 | 信任边界 |
|---|---|---|---|
| 领域服务 | 读写自己的 schema | SQL | 内部 |
| PgBouncer | 连接池 | SQL | 内部 |
| 迁移工具 | DDL | CLI | 运维 |
| 监控 | 慢查询/膨胀 | SQL | 内部 |

- 系统边界：每服务独立 schema；跨域只做逻辑关联；
- 数据边界：业务表带 `account_id`，审计/用量月分区；
- 信任边界：服务 role 最小权限，RLS 兜底。

## 3. 规范决策

| 决策 | 选择 | 理由 |
|---|---|---|
| 主键 | UUIDv7（应用生成） | 有序、分布式可用 |
| 时间 | `timestamptz` UTC | 跨时区一致 |
| 软删 | `deleted_at` | 可恢复/可审计 |
| 并发 | `version` 乐观锁 | 避免覆盖 |
| 唯一键 | 部分唯一索引 | 软删后可复用名称 |
| 金额 | `numeric(18,6)+currency` | 避免浮点 |
| JSON | `jsonb` 仅扩展字段 | 核心列可索引 |
| 跨服务 | 逻辑关联 | 不建物理 FK |

## 4. 总体方案

### 4.1 文字说明

**组成**：账号/项目/会话/文件/资料库/计量/治理/执行八组表；公共约定（时间/软删/版本/租户）；触发器与 RLS。

**主路径**：新功能先定归属与数据域 → 按约定建表/索引 → 写 expand 迁移 → 评审 → 上线；读路径按索引/分区。

**边界与失败点**：表不跨 schema 共享；外键只在同域内建。失败点：缺归属（拒绝）、软删唯一键冲突（部分索引）、RLS 漏配（越权）、DDL 锁（低锁）。

### 4.2 表组

| 组 | 表 | 归属 |
|---|---|---|
| 账号 | accounts/devices/device_tokens/auth_sessions/pairing_codes | account |
| 项目 | projects/project_members/project_settings/project_bindings/project_quota | project |
| 会话 | sessions/session_branches/session_events/session_leases/session_tags/session_shares/checkpoints/export_jobs | session |
| 文件 | files/file_acls/file_versions/upload_sessions/upload_chunks/scan_results | file |
| 资料库 | libraries/documents/chunks/connectors/connector_cursors | library |
| 计量 | usage_records/usage_rollups/price_versions/budgets | metering |
| 治理 | audit_logs/admin_users/tenant_config/scope_grants/work_items/delegations | admin/manager |
| 执行 | agent_defs/tool_calls/invocations/approvals | agent/relay |
| 平台 | notifications/plugin_registry/mcp_servers/skills/skill_versions/outbox_events/idempotency_keys/shard_map/node_presence/migration_jobs/consistency_checks | 各服务 |

### 4.3 时间/软删/版本矩阵

| 表组 | created_at | updated_at | deleted_at | version |
|---|---|---|---|---|
| accounts/projects/sessions/files/libraries/documents | ✓ | ✓ | ✓ | ✓ |
| devices/project_members/session_branches | ✓ | ✓ | — | — |
| budgets/scope_grants/work_items/agent_defs/skills | ✓ | ✓ | — | ✓ |
| usage/audit/chunks/session_events/checkpoints/outbox | ✓ | — | — | — |
| 关联表（file_acls/tags） | ✓ | — | — | — |

规则：可变业务表必须有 `updated_at`（触发器维护）；只追加表只有 `created_at`。

## 5. 关键流程

### 5.1 新增表/字段

**触发**：功能需要新持久化。
**参与方**：服务、Data 组、评审。
**步骤**：

1. 定归属/数据域；
2. 按约定设计字段/约束；
3. 校验时间/软删/版本/唯一键；
4. 写 expand 迁移；
5. 更新 ER/本文档。

**分支**：跨域 → 事件/API；大表 → 分区；敏感 → 加密。
**终态**：可上线。

```mermaid
flowchart LR
    A["需求"] --> B["归属/字段"]
    B --> C["约束/索引"]
    C --> D["评审"]
    D --> E["迁移"]
```

### 5.2 软删与唯一键

**触发**：表需要软删且名称唯一。
**参与方**：表设计、迁移。
**步骤**：

1. 加 `deleted_at`；
2. 去掉普通 unique；
3. 建部分唯一索引；
4. 查询默认过滤；
5. 清理任务按保留期。

**分支**：可空列唯一键 → 拆部分索引。
**终态**：删除后可复用名称。

```mermaid
flowchart LR
    A["软删表"] --> B["部分唯一索引"]
    B --> C["查询过滤"]
    C --> D["清理"]
```

### 5.3 触发器与 RLS

- `set_updated_at()` 触发器维护 `updated_at`；
- 含 `account_id` 的表启用 RLS；
- 每服务独立 role；
- `chunks` 经文档/资料库校验。

## 6. 核心 DDL

### 6.1 公共

```sql
create extension if not exists citext;
create extension if not exists vector;

create or replace function set_updated_at() returns trigger
language plpgsql as $$
begin new.updated_at = now(); return new; end $$;
-- 每张含 updated_at 的表：before update 触发器
```

### 6.2 账号

```sql
create table accounts (
  id uuid primary key,
  email citext not null,
  display_name text not null,
  status text not null default 'active'
    check (status in ('active','suspended','deleted')),
  created_at timestamptz not null default now(),
  updated_at timestamptz not null default now(),
  deleted_at timestamptz,
  version bigint not null default 0
);
create unique index uq_accounts_email on accounts(email) where deleted_at is null;

create table devices (
  id uuid primary key,
  account_id uuid not null references accounts(id),
  node_id text not null,
  name text not null,
  platform text not null check (platform in ('web','android','desktop')),
  status text not null default 'active' check (status in ('active','revoked')),
  last_seen_at timestamptz,
  created_at timestamptz not null default now(),
  updated_at timestamptz not null default now(),
  unique (account_id, node_id)
);

create table device_tokens (
  id uuid primary key,
  device_id uuid not null references devices(id) on delete cascade,
  token_hash bytea not null unique,
  expires_at timestamptz not null,
  revoked_at timestamptz,
  created_at timestamptz not null default now()
);

create table auth_sessions (
  id uuid primary key,
  account_id uuid not null references accounts(id),
  refresh_hash bytea not null unique,
  family_id uuid not null,
  expires_at timestamptz not null,
  revoked_at timestamptz,
  last_used_at timestamptz,
  created_at timestamptz not null default now(),
  updated_at timestamptz not null default now()
);

create table pairing_codes (
  code_hash bytea primary key,
  node_id text not null,
  account_id uuid,
  expires_at timestamptz not null,
  used boolean not null default false,
  created_at timestamptz not null default now()
);
```

### 6.3 项目

```sql
create table projects (
  id uuid primary key,
  account_id uuid not null references accounts(id),
  name text not null,
  slug text not null,
  status text not null default 'active'
    check (status in ('active','archived','deleted')),
  default_agent_id uuid,
  settings jsonb not null default '{}'::jsonb,
  created_at timestamptz not null default now(),
  updated_at timestamptz not null default now(),
  deleted_at timestamptz,
  version bigint not null default 0
);
create unique index uq_projects_slug on projects(account_id, slug) where deleted_at is null;

create table project_members (
  project_id uuid not null references projects(id) on delete cascade,
  account_id uuid not null references accounts(id),
  role text not null check (role in ('owner','admin','member','viewer')),
  created_at timestamptz not null default now(),
  updated_at timestamptz not null default now(),
  primary key (project_id, account_id)
);

create table project_settings (
  project_id uuid primary key references projects(id) on delete cascade,
  default_agent_id uuid,
  default_model text,
  context_rules jsonb not null default '{}'::jsonb,
  updated_at timestamptz not null default now(),
  version bigint not null default 0
);

create table project_bindings (
  project_id uuid not null references projects(id) on delete cascade,
  resource_type text not null,
  resource_id uuid not null,
  created_at timestamptz not null default now(),
  primary key (project_id, resource_type, resource_id)
);

create table project_quota (
  project_id uuid primary key references projects(id) on delete cascade,
  sessions_limit int,
  storage_bytes_limit bigint,
  concurrency_limit int,
  sessions_used int not null default 0,
  storage_bytes_used bigint not null default 0,
  updated_at timestamptz not null default now()
);
```

### 6.4 会话

```sql
create table sessions (
  id uuid primary key,
  account_id uuid not null references accounts(id),
  project_id uuid references projects(id),
  title text not null default '新会话',
  preset_id text,
  agent_id uuid,
  model_id text,
  status text not null default 'active'
    check (status in ('active','archived','deleted')),
  head_branch_id uuid,
  head_event_id text,
  created_at timestamptz not null default now(),
  updated_at timestamptz not null default now(),
  deleted_at timestamptz,
  version bigint not null default 0
);
create index idx_sessions_account on sessions(account_id, updated_at desc)
  where deleted_at is null;

create table session_branches (
  id uuid primary key,
  session_id uuid not null references sessions(id) on delete cascade,
  parent_branch_id uuid references session_branches(id),
  parent_message_id text,
  head_event_id text,
  created_at timestamptz not null default now(),
  updated_at timestamptz not null default now(),
  deleted_at timestamptz
);

create table session_events (
  session_id uuid not null references sessions(id) on delete cascade,
  event_id text not null,
  seq bigint not null,
  type text not null,
  created_at timestamptz not null default now(),
  primary key (session_id, event_id),
  unique (session_id, seq)
);

create table session_leases (
  session_id uuid primary key references sessions(id) on delete cascade,
  owner text not null,
  run_id uuid,
  expires_at timestamptz not null,
  heartbeat_at timestamptz not null default now(),
  created_at timestamptz not null default now()
);

create table session_tags (
  session_id uuid not null references sessions(id) on delete cascade,
  tag text not null,
  created_at timestamptz not null default now(),
  primary key (session_id, tag)
);

create table session_shares (
  token text primary key,
  session_id uuid not null references sessions(id) on delete cascade,
  expires_at timestamptz,
  revoked_at timestamptz,
  created_at timestamptz not null default now()
);

create table checkpoints (
  id uuid primary key,
  session_id uuid not null references sessions(id) on delete cascade,
  message_head text not null,
  workspace_key text,
  side_effects jsonb not null default '[]'::jsonb,
  created_at timestamptz not null default now()
);
```

### 6.5 文件与资料库

```sql
create table files (
  id uuid primary key,
  account_id uuid not null references accounts(id),
  project_id uuid references projects(id),
  session_id uuid references sessions(id),
  object_key text not null unique,
  name text not null,
  mime text not null,
  size_bytes bigint not null check (size_bytes >= 0),
  sha256 bytea not null,
  status text not null default 'ready'
    check (status in ('uploading','scanning','ready','quarantined','deleted')),
  created_at timestamptz not null default now(),
  updated_at timestamptz not null default now(),
  deleted_at timestamptz,
  version bigint not null default 0
);

create table file_acls (
  file_id uuid not null references files(id) on delete cascade,
  subject_type text not null check (subject_type in ('account','project','role')),
  subject_id uuid not null,
  permission text not null check (permission in ('read','write','admin')),
  created_at timestamptz not null default now(),
  primary key (file_id, subject_type, subject_id, permission)
);

create table file_versions (
  file_id uuid not null references files(id) on delete cascade,
  version int not null,
  object_key text not null,
  size_bytes bigint not null,
  sha256 bytea not null,
  created_at timestamptz not null default now(),
  primary key (file_id, version)
);

create table upload_sessions (
  id uuid primary key,
  file_id uuid not null references files(id) on delete cascade,
  status text not null default 'uploading'
    check (status in ('uploading','scanning','ready','quarantined','aborted')),
  chunk_size int not null,
  total_chunks int not null,
  expires_at timestamptz not null,
  created_at timestamptz not null default now(),
  updated_at timestamptz not null default now()
);

create table upload_chunks (
  session_id uuid not null references upload_sessions(id) on delete cascade,
  idx int not null,
  etag text,
  size_bytes int not null,
  created_at timestamptz not null default now(),
  primary key (session_id, idx)
);

create table scan_results (
  file_id uuid primary key references files(id) on delete cascade,
  mime text not null,
  clean boolean not null,
  engine text not null,
  scanned_at timestamptz not null default now()
);

create table libraries (
  id uuid primary key,
  account_id uuid not null references accounts(id),
  project_id uuid references projects(id),
  name text not null,
  status text not null default 'ready'
    check (status in ('indexing','ready','failed')),
  embedding_model text not null,
  created_at timestamptz not null default now(),
  updated_at timestamptz not null default now(),
  deleted_at timestamptz,
  version bigint not null default 0
);

create table documents (
  id uuid primary key,
  library_id uuid not null references libraries(id) on delete cascade,
  file_id uuid references files(id),
  source text not null,
  title text not null,
  mime text not null,
  size_bytes bigint not null default 0,
  checksum text not null,
  status text not null default 'pending'
    check (status in ('pending','parsed','indexed','failed')),
  created_at timestamptz not null default now(),
  updated_at timestamptz not null default now(),
  deleted_at timestamptz,
  version bigint not null default 0
);
create unique index uq_documents_checksum on documents(library_id, checksum)
  where deleted_at is null;

create table chunks (
  id uuid primary key,
  document_id uuid not null references documents(id) on delete cascade,
  ordinal int not null,
  content text not null,
  token_count int not null,
  embedding vector(1536),
  model_version text not null,
  metadata jsonb not null default '{}'::jsonb,
  created_at timestamptz not null default now(),
  unique (document_id, ordinal)
);
create index idx_chunks_embedding on chunks using hnsw (embedding vector_cosine_ops);

create table connectors (
  id uuid primary key,
  library_id uuid not null references libraries(id) on delete cascade,
  type text not null,
  status text not null default 'active',
  token_ref text,
  created_at timestamptz not null default now(),
  updated_at timestamptz not null default now()
);

create table connector_cursors (
  connector_id uuid primary key references connectors(id) on delete cascade,
  cursor text,
  watermark timestamptz,
  updated_at timestamptz not null default now()
);
```

### 6.6 计量与治理

```sql
create table usage_records (
  id uuid not null,
  account_id uuid not null,
  project_id uuid,
  session_id uuid,
  run_id uuid,
  model text not null,
  price_version text,
  input_tokens int not null default 0,
  output_tokens int not null default 0,
  cost numeric(18,6),
  currency char(3) not null default 'USD',
  unpriced boolean not null default false,
  latency_ms int,
  status text not null default 'ok' check (status in ('ok','error','cancelled')),
  created_at timestamptz not null default now(),
  primary key (created_at, id)
) partition by range (created_at);

create table usage_rollups (
  day date not null,
  account_id uuid not null,
  project_id uuid not null default '00000000-0000-0000-0000-000000000000',
  model text not null,
  input_tokens bigint not null default 0,
  output_tokens bigint not null default 0,
  cost numeric(18,6) not null default 0,
  updated_at timestamptz not null default now(),
  primary key (day, account_id, project_id, model)
);

create table budgets (
  id uuid primary key,
  account_id uuid not null,
  project_id uuid,
  period text not null,
  limit_amount numeric(18,6) not null,
  spent_amount numeric(18,6) not null default 0,
  currency char(3) not null default 'USD',
  action text not null default 'alert'
    check (action in ('alert','throttle','suspend')),
  created_at timestamptz not null default now(),
  updated_at timestamptz not null default now(),
  version bigint not null default 0
);
create unique index uq_budgets_account on budgets(account_id, period) where project_id is null;
create unique index uq_budgets_project on budgets(account_id, project_id, period) where project_id is not null;

create table audit_logs (
  id uuid not null,
  account_id uuid,
  actor_type text not null,
  actor_id text not null,
  action text not null,
  resource_type text not null,
  resource_id text,
  result text not null check (result in ('allow','deny','error')),
  trace_id text,
  detail jsonb not null default '{}'::jsonb,
  created_at timestamptz not null default now(),
  primary key (created_at, id)
) partition by range (created_at);

create table scope_grants (
  id uuid primary key,
  manager_id uuid not null,
  account_id uuid not null,
  project_id uuid,
  capabilities text[] not null,
  status text not null default 'active' check (status in ('active','revoked','expired')),
  expires_at timestamptz,
  revoked_at timestamptz,
  created_at timestamptz not null default now(),
  updated_at timestamptz not null default now(),
  version bigint not null default 0
);

create table work_items (
  id uuid primary key,
  account_id uuid not null,
  project_id uuid,
  title text not null,
  status text not null default 'open'
    check (status in ('open','doing','done','cancelled')),
  owner_id uuid,
  due_at timestamptz,
  completed_at timestamptz,
  source_session_id uuid,
  created_at timestamptz not null default now(),
  updated_at timestamptz not null default now(),
  deleted_at timestamptz,
  version bigint not null default 0
);
```

### 6.7 执行与平台

```sql
create table agent_defs (
  id uuid primary key,
  account_id uuid not null,
  name text not null,
  version int not null,
  config jsonb not null,
  status text not null default 'draft'
    check (status in ('draft','published','archived')),
  created_at timestamptz not null default now(),
  updated_at timestamptz not null default now(),
  deleted_at timestamptz,
  unique (account_id, name, version)
);
create unique index uq_agent_published on agent_defs(account_id, name)
  where status = 'published' and deleted_at is null;

create table tool_calls (
  id uuid primary key,
  run_id uuid not null,
  call_id text not null,
  tool text not null,
  args_hash text not null,
  status text not null default 'pending'
    check (status in ('pending','running','succeeded','failed','cancelled')),
  error_code text,
  duration_ms int,
  created_at timestamptz not null default now(),
  updated_at timestamptz not null default now(),
  unique (run_id, call_id)
);

create table invocations (
  id uuid primary key,
  account_id uuid not null,
  source text not null,
  target_node_id uuid,
  capability text not null,
  args_hash text not null,
  status text not null default 'pending'
    check (status in ('pending','waiting_approval','running','succeeded','failed','cancelled')),
  deadline timestamptz,
  created_at timestamptz not null default now(),
  updated_at timestamptz not null default now(),
  completed_at timestamptz
);

create table approvals (
  id uuid primary key,
  invocation_id uuid not null references invocations(id) on delete cascade,
  params_hash text not null,
  status text not null default 'pending'
    check (status in ('pending','approved','denied','expired','consumed')),
  expires_at timestamptz not null,
  decided_by uuid,
  decided_at timestamptz,
  created_at timestamptz not null default now(),
  updated_at timestamptz not null default now()
);

create table notifications (
  id uuid primary key,
  account_id uuid not null,
  type text not null,
  priority text not null default 'normal' check (priority in ('high','normal')),
  payload jsonb not null default '{}'::jsonb,
  read_at timestamptz,
  created_at timestamptz not null default now(),
  updated_at timestamptz not null default now()
);

create table plugin_registry (
  id text not null,
  version text not null,
  source text not null,
  signature text,
  manifest jsonb not null,
  status text not null default 'installed',
  created_at timestamptz not null default now(),
  updated_at timestamptz not null default now(),
  deleted_at timestamptz,
  primary key (id, version)
);

create table skills (
  id uuid primary key,
  account_id uuid not null,
  name text not null,
  status text not null default 'draft',
  created_at timestamptz not null default now(),
  updated_at timestamptz not null default now(),
  deleted_at timestamptz,
  version bigint not null default 0
);

create table outbox_events (
  id uuid primary key,
  aggregate_type text not null,
  aggregate_id uuid not null,
  type text not null,
  payload jsonb not null,
  created_at timestamptz not null default now(),
  published_at timestamptz,
  attempts int not null default 0
);
create index idx_outbox_unpublished on outbox_events(created_at) where published_at is null;

create table shard_map (
  account_id uuid primary key,
  shard_id text not null,
  state text not null default 'active',
  updated_at timestamptz not null default now()
);

create table idempotency_keys (
  key text primary key,
  scope text not null,
  response jsonb,
  expires_at timestamptz not null,
  created_at timestamptz not null default now()
);
```

### 6.8 平台与运维补充

```sql
create table price_versions (
  id uuid primary key,
  model text not null,
  input_price numeric(18,6) not null,
  output_price numeric(18,6) not null,
  currency char(3) not null default 'USD',
  effective_at timestamptz not null,
  created_at timestamptz not null default now(),
  unique (model, effective_at)
);

create table notification_prefs (
  account_id uuid not null,
  type text not null,
  channel text not null check (channel in ('in_app','push','email')),
  enabled boolean not null default true,
  quiet_hours jsonb not null default '{}'::jsonb,
  created_at timestamptz not null default now(),
  updated_at timestamptz not null default now(),
  primary key (account_id, type, channel)
);

create table mcp_servers (
  id uuid primary key,
  name text not null unique,
  transport text not null check (transport in ('stdio','http')),
  url text,
  source text not null,
  signature text,
  status text not null default 'active',
  created_at timestamptz not null default now(),
  updated_at timestamptz not null default now(),
  deleted_at timestamptz
);

create table skill_versions (
  skill_id uuid not null references skills(id) on delete cascade,
  version int not null,
  prompt text not null,
  tools jsonb not null default '[]'::jsonb,
  deps jsonb not null default '[]'::jsonb,
  status text not null default 'published',
  created_at timestamptz not null default now(),
  primary key (skill_id, version)
);

create table admin_users (
  id uuid primary key,
  account_id uuid not null references accounts(id),
  role text not null,
  status text not null default 'active',
  created_at timestamptz not null default now(),
  updated_at timestamptz not null default now()
);

create table admin_roles (
  role text primary key,
  permissions text[] not null,
  updated_at timestamptz not null default now()
);

create table tenant_config (
  tenant_id uuid primary key,
  version bigint not null default 0,
  config jsonb not null default '{}'::jsonb,
  updated_at timestamptz not null default now()
);

create table providers (
  id uuid primary key,
  name text not null unique,
  endpoint text,
  key_ref text,
  status text not null default 'active',
  created_at timestamptz not null default now(),
  updated_at timestamptz not null default now()
);

create table models (
  id uuid primary key,
  provider_id uuid not null references providers(id),
  model text not null,
  capabilities jsonb not null default '[]'::jsonb,
  context_window int,
  price_in numeric(18,6),
  price_out numeric(18,6),
  currency char(3) not null default 'USD',
  status text not null default 'active',
  created_at timestamptz not null default now(),
  updated_at timestamptz not null default now(),
  unique (provider_id, model)
);

create table model_quotas (
  scope text not null,
  model text not null,
  rpm int,
  tpm int,
  daily_cost numeric(18,6),
  used_cost numeric(18,6) not null default 0,
  updated_at timestamptz not null default now(),
  primary key (scope, model)
);

create table agent_evals (
  id uuid primary key,
  agent_id uuid not null,
  version int not null,
  dataset text not null,
  score numeric(6,4),
  passed boolean not null,
  created_at timestamptz not null default now()
);

create table agent_rollouts (
  agent_id uuid not null,
  version int not null,
  scope text not null,
  percent int not null check (percent between 0 and 100),
  status text not null default 'active',
  updated_at timestamptz not null default now(),
  primary key (agent_id, version, scope)
);

create table delegations (
  id uuid primary key,
  manager_id uuid not null,
  project_id uuid not null,
  agent_id uuid,
  child_run_id uuid,
  status text not null default 'pending'
    check (status in ('pending','running','succeeded','failed','cancelled')),
  created_at timestamptz not null default now(),
  updated_at timestamptz not null default now()
);

create table connector_documents (
  connector_id uuid not null references connectors(id) on delete cascade,
  external_id text not null,
  hash text not null,
  status text not null default 'synced',
  updated_at timestamptz not null default now(),
  primary key (connector_id, external_id)
);

create table preview_jobs (
  id uuid primary key,
  file_id uuid not null references files(id) on delete cascade,
  status text not null default 'pending'
    check (status in ('pending','running','done','failed')),
  converter_version text,
  error text,
  created_at timestamptz not null default now(),
  updated_at timestamptz not null default now()
);

create table preview_cache (
  key text primary key,
  file_id uuid not null references files(id) on delete cascade,
  format text not null,
  object_key text not null,
  expires_at timestamptz,
  created_at timestamptz not null default now()
);

create table export_jobs (
  id uuid primary key,
  account_id uuid not null,
  session_id uuid,
  format text not null check (format in ('json','markdown')),
  status text not null default 'pending'
    check (status in ('pending','running','done','failed')),
  object_key text,
  checksum text,
  created_at timestamptz not null default now(),
  updated_at timestamptz not null default now(),
  completed_at timestamptz
);

create table node_presence (
  node_id uuid primary key,
  account_id uuid not null,
  status text not null default 'offline' check (status in ('online','offline')),
  last_seen_at timestamptz,
  created_at timestamptz not null default now(),
  updated_at timestamptz not null default now()
);

create table migration_jobs (
  id uuid primary key,
  phase text not null,
  status text not null,
  cursor text,
  started_at timestamptz not null default now(),
  updated_at timestamptz not null default now()
);

create table consistency_checks (
  id uuid primary key,
  scope text not null,
  head_event_id text,
  status text not null,
  last_check_at timestamptz not null default now()
);
```

## 7. 权限、安全与审计

- 每服务独立 role，最小权限；
- 含 `account_id` 的表启用 RLS；
- `chunks` 经 `documents → libraries` 校验；
- DDL 由受限 role 执行；
- 敏感字段加密/脱敏。

## 8. 失败、降级与可观测性

| 场景 | 行为 | 错误码 | 告警 |
|---|---|---|---|
| 缺归属 | 拒绝上线 | — | 有 |
| 软删唯一冲突 | 部分索引 | — | 有 |
| RLS 漏配 | 测试拦截 | `RLS_MISSING` | 有 |
| DDL 锁 | 低锁/分批 | `DDL_LOCK` | 有 |

## 9. 质量与风险

| 属性 | 目标 |
|---|---|
| 性能 | 核心查询 p95 ≤50ms |
| 一致 | 租约/分支正确 |
| 安全 | 跨账号 0 |
| 迁移 | 可回滚 |

风险：表膨胀、索引过多、向量维度绑定、软删残留；缓解见 03/05/06。

## 10. 追溯与术语

| 需求 | 设计章节 |
|---|---|
| DB-001..005 | 3/4/6 |
| DB-013 | 7 |

术语：

- **部分唯一索引**：带 where 的唯一约束；
- **RLS**：行级安全；
- **软删**：标记删除，可恢复；
- **乐观锁**：version 检测并发。
