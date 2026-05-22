# Platform Slim-Down — Stage 0：部署前事实校准

> 创建：2026-05-22
> 母 plan：[`platform-slim-down.md`](./platform-slim-down.md) §2
> 状态：草稿（待用户 review 后执行）
> 性质：plan-only，不动代码；输出 3 份现状记录，作为 Stage 1 部署 PR 的前置条件

## 0. 目标与边界

### 0.1 目标

在 Stage 1 动代码前确认 3 件事实/配置，避免部署精简后才发现：

- 邮件回流域名错（reset-password / email-change 邮件指错地方）
- session / cookie 行为与预期不符
- Zeabur 单服务构建命令错（部署成功但运行炸）

### 0.2 边界

- **不动代码**（含 `server/src/*` / `client/src/*` / `vercel.json` / 任何 config 文件）
- **不动 Supabase Dashboard**（核查 only；如发现需改，独立 PR + 用户确认后再操作）
- **不动 Zeabur Dashboard**（同上）
- 不在 Stage 0 处理 npm audit failure（独立任务）

## 1. 核查任务

### 1.1 koa-session / token 现状核查

**目的**：确认 SD-002 假设事实（cookie-based session、token 存 cookie）。

**步骤**：

1. 读 `server/src/index.js` 中 `koa-session` 实例化配置
2. 读 `server/src/middleware/auth.js` 看 `ctx.session` 写入了哪些字段
3. 本地启动 server，登录后用 curl / devtools 看 `Set-Cookie` 响应头
4. 记录到 §3.1

**关注点**：
- `koa-session` 是否配置了 `store`（默认 cookie-based）
- Cookie name（默认 `koa:sess`）
- Cookie 内容编码（base64 JSON / 加密 / 签名）
- 是否含 `access_token` / `refresh_token`
- Cookie 总大小（cookie-based session 接近 4KB 上限会有问题）

### 1.2 Supabase Auth URL 配置核查

**目的**：确认切 Zeabur 后邮件回流域名不会失效。

**涉及的邮件流**：

| 邮件流 | 回流路径 |
|---|---|
| 注册确认 | `/auth/callback?type=signup` |
| 忘记密码 | `/reset-password` |
| 改邮箱确认 | `/auth/callback?type=email_change` |
| Magic link / recovery | `/auth/callback?type=recovery` |

**步骤**：

1. 用户提供 Supabase Dashboard → Authentication → URL Configuration：
   - Site URL 当前值
   - Redirect URLs 列表
2. 用户确认 Stage 1 落地后的 Zeabur 前端域名（默认 / 自定义）
3. 输出"需改清单"或"无需改"判定到 §3.2

**改 Supabase Dashboard 触发条件**：
- 如 §3.2 需改，**派生独立 PR**：`chore(infra): update Supabase Auth URL for Zeabur unified domain`
- 用户在 Dashboard 操作后，PR 内容是文档变更说明 + commit
- 该 PR 合并是 Stage 1 部署 PR 的前置依赖

### 1.3 Zeabur 单服务配置决策

**目的**：确定 Zeabur 单服务的 build / start / port，避免部署后炸。

**需用户提供**：

| 项 | 来源 |
|---|---|
| 当前 Root Directory | Zeabur Dashboard → Service → Settings |
| 当前 Build command | 同上 |
| 当前 Start command | 同上 |
| 当前 Port 设置 | 同上 |
| 当前 Node version | 同上 |

**Stage 1 目标值（待用户在 §3.3 拍）**：

| 项 | 候选值 | 说明 |
|---|---|---|
| Root Directory | repo root | 不再是 `server/` 子目录 |
| Build command | `npm ci && npm run build --workspace=client` | 同时装 root + workspace 依赖 + 构建前端 |
| Start command | `npm start --workspace=server` 或 `node server/src/index.js` | 待用户确认现有 `server/package.json` start 脚本 |
| Port | `$PORT`（自动绑定） | Zeabur 注入 |
| Node version | 跟 CI 一致 = `20` | 见 `.github/workflows/ci.yml` |

**改 Zeabur Dashboard 触发条件**：
- §3.3 拍完后，Stage 1 部署 PR 包含代码改动 + Zeabur Dashboard 操作步骤
- Dashboard 操作由用户执行；本 plan 只输出操作清单

## 2. 不在 Stage 0 范围

| 项 | 归属 |
|---|---|
| 代码改动（Koa 加 koa-static / 删 vercel.json / 等） | Stage 1 |
| 文档 4 份合并 + AGENTS.md 精简 | Stage 2 |
| 旧 plans / audits 归档 | Stage 3 |
| D1 / D2 / D3 决策落地（main 分支策略 / CodeQL / auto-merge） | Stage 4 |
| session 存储迁移 / 限流换 Redis / 监控引入 | 已 defer，不动 |
| npm audit failure 排查 | 独立任务 |

## 3. 现状记录区（执行时填写）

### 3.1 koa-session 现状

| 项 | 实际值 | 备注 |
|---|---|---|
| `koa-session` store 配置 | _待填_ | |
| Cookie name | _待填_ | |
| Cookie 内容编码 | _待填_ | |
| `ctx.session` 写入字段 | _待填_ | |
| Cookie 大小（已登录） | _待填_ | |

**结论**：_待填_（cookie-based 假设是否成立 / 是否与 ARCHITECTURE.md §2 描述冲突）

### 3.2 Supabase Auth URL 现状

| 配置项 | 当前值 | Stage 1 后是否需改 |
|---|---|---|
| Site URL | _待填_ | _待填_ |
| Redirect URLs | _待填_ | _待填_ |

**Stage 1 后的 Zeabur 前端域名**：_待填_

**需改清单**：_待填_（如需改，是否派生独立 PR）

### 3.3 Zeabur 服务配置现状

| 配置项 | 当前值 | Stage 1 目标值 |
|---|---|---|
| Root Directory | _待填_ | repo root |
| Build command | _待填_ | `npm ci && npm run build --workspace=client` |
| Start command | _待填_ | _待用户确认_ |
| Port | _待填_ | `$PORT` |
| Node version | _待填_ | `20`（跟 CI 对齐） |

**Stage 1 改动清单**：_待填_

## 4. 验收

- §3.1 / §3.2 / §3.3 三块全部填完
- 如 §3.2 需改 Supabase Auth URL → 独立 PR 已合（Stage 1 PR 前置依赖）
- 如 §3.3 需改 Zeabur Dashboard → 操作清单已写入 Stage 1 子 plan
- 母 plan §8 Stage 0 行回填本 plan 链接 ✅（本 PR 一并改）

## 5. 风险

| 风险 | 处置 |
|---|---|
| 用户不便提供 Supabase / Zeabur dashboard 截图 | 接受用户文字记录配置值 |
| 发现 session 实际是其他实现（非 cookie-based） | 中止 Stage 1，先做 auth-session audit，修订母 plan §3.2 表述；SD-002 处置方案重审 |
| Zeabur 单服务 build 命令需要特殊处理 monorepo | 派生独立 plan；不引入 turbo / pnpm（违反母 plan 硬约束） |
| Supabase Redirect URLs 改动影响 prod 用户 | Dashboard 改动按高风险流程：先列影响范围 + 回滚 + 用户确认 |

## 6. D1-D8 决策结果（执行时引用）

母 plan §7 决策已于 2026-05-22 全部拍定：

| ID | 结果 | 落地 Stage |
|---|---|---|
| D1 | `main` 留快照，不部署 | Stage 4 |
| D2 | `codeql.yml` 改 weekly schedule | Stage 4 |
| D3 | `develop-pr-auto-merge.yml` 保留 | 不动作 |
| D4 | 业务 plan 1.x-4 全保留 | 不动作 |
| D5+D6 | Stage 2 重写 ARCHITECTURE 时一并修正 SD-002 描述事实，然后归档 `spec-debt.md` | Stage 2 + Stage 3 |
| D7 | Vercel 暂停 1-2 周后删 | Stage 1 + 观察期 + Stage 4 |
| D8 | CI 保留 lint + test + client build | 已是现状 |

## 7. 维护说明

- 本 plan 执行后，§3 现状记录区填完即关闭；不归档（作为 Stage 1 部署 PR 的依据保留）
- 全部 stage 完成、母 plan 归档时本 plan 一并归 `docs/archive/`
