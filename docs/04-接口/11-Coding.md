# Coding

> 上级：[接口文档索引](00-索引.md) · 设计：[Plan 与 Spec](../03-设计文档/03-Coding/02-Plan与Spec设计.md) · [编辑与 Diff](../03-设计文档/03-Coding/03-编辑与Diff设计.md) · [验证与终端](../03-设计文档/03-Coding/04-验证与终端设计.md)

## 1. 模型

```
Repo → Plan → Spec → Patch → Verify → Commit → PR
```

- Plan 必须先批准才能生成 Spec/Patch；
- Patch 基于 base，冲突拒绝；
- 提交前必须有通过的 Verify；
- 受保护分支不能直接 push。

## 2. 仓库

| 方法 | 路径 | 请求 | 响应 |
|---|---|---|---|
| POST | `/coding/repos` | `{url, branch?}` | `{repoId,status}` |
| GET | `/coding/repos/:id` | — | `Repo` |
| GET | `/coding/repos/:id/map` | — | `{files,symbols,stale}` |

克隆失败 `502 REPO_CLONE_FAILED`；索引过期 `409 INDEX_STALE`。

## 3. Plan 与 Spec

| 方法 | 路径 | 请求 | 响应 |
|---|---|---|---|
| POST | `/coding/plans` | `{task, repoId}` | `{planId}` |
| GET | `/coding/plans/:id` | — | `Plan` |
| POST | `/coding/plans/:id/approve` | — | `{spec}` |
| POST | `/coding/plans/:id/reject` | `{reason}` | `{ok:true}` |

- 生成失败 `422 PLAN_FAILED`；
- 批准时 HEAD 变化 `409 HEAD_CHANGED`，需重新生成；
- 未批准应用 `409 PLAN_NOT_APPROVED`。

## 4. Patch

| 方法 | 路径 | 请求 | 响应 |
|---|---|---|---|
| POST | `/coding/patches` | `{runId}` | `{patchId}` |
| GET | `/coding/patches/:id/diff` | — | `text/x-diff` |
| POST | `/coding/patches/:id/apply` | `{hunks?}` | `{applied,conflicts}` |
| POST | `/coding/patches/:id/rollback` | — | `{ok:true}` |

- base 不匹配 `422 BASE_MISMATCH`；
- 回滚快照缺失 `409 SNAPSHOT_MISSING`；
- 部分应用返回冲突列表，不静默覆盖。

## 5. 验证

| 方法 | 路径 | 请求 | 响应 |
|---|---|---|---|
| POST | `/coding/verify` | `{commit, commands}` | `{verifyId,status}` |
| GET | `/coding/verify/:id` | — | `{status,logs,exitCode}` |

- 验证在沙箱执行，禁网/限资源；
- 失败 `422 VERIFY_FAILED`；
- 超时按失败处理，保留日志。

## 6. 提交与 PR

| 方法 | 路径 | 请求 | 响应 |
|---|---|---|---|
| POST | `/coding/commit` | `{task, verifyId}` | `{sha}` |
| POST | `/coding/pr` | `{branch, title, body?}` | `{prUrl}` |
| POST | `/coding/pr/:id/merge` | `{strategy}` | `{ok:true}` |

- 未验证提交 `409 VERIFY_REQUIRED`；
- PR 失败 `502 PR_FAILED`；
- 受保护分支 `403 PROTECTED_BRANCH`；
- 合并策略：`merge` / `squash` / `rebase`。

## 7. 错误

统一格式见 [02-错误码设计](02-错误码设计.md)。

| code | alias | HTTP | 场景 |
|---|---|---:|---|
| `30700101` | `REPO_CLONE_FAILED` | 502 | 克隆失败 |
| `30500201` | `INDEX_STALE` | 409 | 索引过期 |
| `30101501` | `PLAN_FAILED` | 422 | Plan 生成失败 |
| `30501501` | `PLAN_NOT_APPROVED` | 409 | 未批准 |
| `30501502` | `HEAD_CHANGED` | 409 | HEAD 变化 |
| `30501201` | `BASE_MISMATCH` | 422 | Base 不匹配 |
| `30501202` | `SNAPSHOT_MISSING` | 409 | 快照缺失 |
| `30501301` | `VERIFY_FAILED` | 422 | 验证失败 |
| `30501302` | `VERIFY_REQUIRED` | 409 | 未验证 |
| `30501401` | `PROTECTED_BRANCH` | 403 | 受保护分支 |
| `30501402` | `PR_FAILED` | 502 | PR 失败 |
