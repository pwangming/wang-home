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

> 核查方式：纯代码阅读（`server/src/index.js` + `server/src/middleware/auth.js` + `server/src/routes/auth.js`）；未本地实测 cookie 大小（代码层结论已覆盖核查目的，精确大小不影响 Stage 1 决策）。
> 核查日期：2026-05-22

| 项 | 实际值 | 来源 |
|---|---|---|
| `koa-session` store 配置 | **无 `store` 字段** → 默认 cookie-based session | `server/src/index.js:26-33` |
| Cookie name | 值 cookie：`session`；签名 cookie：`session.sig` | `key: 'session'` + koa-session 默认行为 |
| Cookie 内容编码 | base64-encoded JSON，**未加密**，HMAC 签名（key = `SESSION_SECRET`） | koa-session 默认 + `app.keys = [sessionSecret]` |
| `ctx.session` 写入字段 | `supabaseAccessToken` / `supabaseRefreshToken` / `userId` / `maxAge` | `routes/auth.js:130-132 / 163-166 / 405-408`、`middleware/auth.js:25-26` |
| Cookie 安全标志 | `httpOnly: true` / `sameSite: 'lax'` / `secure: production-only` | `server/src/index.js:28-30` |
| Cookie 大小（预估） | ~2-3 KB（access_token ~1.2KB + refresh_token ~0.1KB + userId 36 + JSON 包装 + base64 33% 膨胀） | 代码层推断；未实测 |

**结论**：

1. **cookie-based session 假设完全成立**：koa-session 无外部 store，access_token + refresh_token + userId 全部存在浏览器 cookie 中。
2. **`docs/ARCHITECTURE.md` §2 描述与实际行为严重冲突**：
   - ARCHITECTURE.md §2 写 "Supabase access_token / refresh_token 只存于 Koa 服务端 session，不下发给浏览器；浏览器只持有服务端 session ID"
   - 实际：浏览器持有的 `session` cookie 就是 token 本体（base64 编码 + HMAC 签名，**未加密**）
   - `HttpOnly` 仅阻止 `document.cookie` 读取，不能防 XSS dump、浏览器扩展、服务器日志、CDN access log 等攻击面
3. **SD-002 完全成立**：现有 spec-debt 台账 SD-002 描述准确。
4. **对 Stage 2 重写 `docs/architecture.md` 的指引**：
   - §2 必须按真实行为重写（cookie-based session、token 在 cookie 中、未加密只签名）
   - 不能继续宣称 "token only on server / browser only has session id"
   - 描述风险时不要写 "进程内存重启清空"（错），应写 "cookie 持久化时间由 maxAge 控制 / session-cookie 关浏览器即失效 / rememberMe 30 天"
5. **对 Stage 1 部署精简的指引**：本 plan 不动 session 实现；Stage 1 部署单服务后 cookie 同源自然生效，行为不变。
6. **是否升级为安全问题**：
   - 本次精简范围内不动 session 存储实现（用户硬约束 "现有功能行为不改"）
   - 但 ARCHITECTURE.md §2 描述错误本身就是 spec 失真，会误导后续 auth/payment 改动的安全判断
   - **建议**：Stage 2 重写时同步降低风险表述（明确告知 token 在 cookie 中），并把 "session 存储迁移到外部 store / 加密 cookie" 留作 Vision 之外的独立后续 plan，不并入本精简

### 3.2 Supabase Auth URL 现状

> 核查日期：2026-05-22（用户提供 Dashboard 截图）

**Site URL**：`https://client-inky-two.vercel.app`（Vercel 旧域名）

**Redirect URLs（7 条）**：

| # | 当前值 | 类型 | Stage 1 后处置 |
|---|---|---|---|
| 1 | `http://127.0.0.1:3000` | 本地 dev | **保留** |
| 2 | `https://client-inky-two.vercel.app/**` | Vercel prod | **删** |
| 3 | `https://client-inky-two.vercel.app/reset-password` | Vercel prod | **删**（被 #2 覆盖；本来就冗余） |
| 4 | `https://*.vercel.app/reset-password` | Vercel 通配 | **删**（过宽 + Vercel 下线后无意义） |
| 5 | `https://*-wangwang4467-1105s-projects.vercel.app/reset-password` | Vercel preview | **删** |
| 6 | `http://localhost:3000/reset-password` | 本地 dev | **保留**（虽然被 #1 + `/**` 写法可覆盖，但保留兼容） |
| 7 | `https://*-wangwang4467-1105s-projects.vercel.app/**` | Vercel preview | **删** |

**Stage 1 后的 Zeabur 前端域名**：_待用户拍_

候选：
- (a) Zeabur 默认子域名（如 `wang-home.zeabur.app`，由 Zeabur 控制台显示；Stage 1 部署完成时确认实际值）
- (b) 自定义域名（用户绑定）

**需改清单（Stage 1 子 plan 内容）**：

1. **Site URL** 改为 Stage 1 落地的 Zeabur 前端域名（必改，否则 Supabase 邮件回流链接全坏）
2. **删 5 条 Vercel 相关 Redirect URLs**（#2 / #3 / #4 / #5 / #7）
3. **新增 1 条** Zeabur 域名 Redirect URL：`https://<zeabur-frontend-domain>/**`
4. **保留 2 条** 本地 dev URL（#1 / #6）
5. **可选清理**：#6 在添加 `http://localhost:3000/**` 后可改为通配，避免硬编码 `/reset-password` 路径
6. **可选清理**：#1 在添加 `http://127.0.0.1:3000/**` 后可改为通配

**派生 PR 计划**：

- 这是改 Supabase Dashboard 的高风险操作（影响邮件回流），按 AGENTS.md 高风险流程独立 PR
- PR 内容是文档变更（在 Stage 1 子 plan 的"操作清单"小节列出 dashboard 步骤）
- 用户在 Dashboard 操作 + commit "ops note" + Stage 1 部署 PR 合并 = 顺序绑定
- **关键约束**：Supabase Dashboard 改动**必须在** Stage 1 Vercel 项目暂停之**前**完成；否则有时间窗口邮件回流会失败

### 3.3 Zeabur 服务配置现状

> 核查日期：2026-05-22（用户提供配置 + Dockerfile）

**部署模式**：Docker（自定义 Dockerfile），不是 Buildpack 自动检测

**当前 Dockerfile**（用户提供）：

```dockerfile
FROM node:22-alpine
LABEL "language"="nodejs"
LABEL "framework"="koa"

WORKDIR /src

COPY server/package*.json ./
RUN npm install

COPY server/ .

EXPOSE 4000

CMD ["npm", "start"]
```

**配置项对比**：

| 配置项 | 当前值 | Stage 1 目标值 | 是否改 |
|---|---|---|---|
| Root Directory | `/server` | repo root（`/`） | **改** |
| Build context | repo root（由 Dockerfile `COPY server/...` 推断） | repo root | 不变 |
| 装的依赖 | 只 `server/package.json` | root workspace + `client/` + `server/` | **改** |
| Client 构建 | **无**（Vercel 单独构建 client） | 在 Docker 内 `npm run build --workspace=client` | **改** |
| 静态资源服务 | **无**（Vercel 服务） | Koa + `koa-static` 服务 `client/dist` | **改**（Stage 1 代码改动） |
| Start command | `CMD ["npm", "start"]`（cwd = `/src`，相当于 `server` 目录） | `CMD ["npm", "--workspace=server", "start"]`（cwd = `/app` = repo root） | **改** |
| Port | `EXPOSE 4000`（硬编码） | `EXPOSE ${PORT:-4000}` 或保留 4000（Zeabur 注入 PORT 环境变量给 koa） | 微改 |
| Node version | 22 | 22 | **不改**；建议 CI 升到 22 同步对齐 |

**配置矛盾说明（已和用户对齐）**：

Zeabur Root Directory 设为 `/server`，但 Dockerfile 里写 `COPY server/...`——按字面理解 build context = `/server` 时 `COPY server/...` 应该失败。用户确认当前能正常部署，推测 Zeabur Docker 模式下 Root Directory 仅用于服务识别，实际 build context 还是 repo root。Stage 1 改成 Root Directory = `/`（repo root）即可让配置与 Dockerfile 行为一致，消除隐式假设。

**Stage 1 改动清单**：

1. **Zeabur Dashboard**：
   - Root Directory `/server` → `/`
2. **Dockerfile 重写**（Stage 1 子 plan 落地）：
   ```dockerfile
   FROM node:22-alpine
   WORKDIR /app

   # 装 workspace 依赖
   COPY package*.json ./
   COPY client/package*.json ./client/
   COPY server/package*.json ./server/
   RUN npm ci

   # 拷贝源码
   COPY . .

   # 构建前端
   RUN npm run build --workspace=client

   EXPOSE 4000

   # 启动后端（Koa 同时服务前端静态资源 + /api）
   CMD ["npm", "--workspace=server", "start"]
   ```
3. **CI workflow `NODE_VERSION`**：`20` → `22`（跟 Zeabur 对齐，避免本地构建过 / 远端构建炸的版本差）
4. **server 端口**：保持 `process.env.PORT || 4000`（`server/src/index.js:81` 已是这样，无需改）
5. **Stage 1 子 plan 须同时覆盖**：
   - Koa 加 `koa-static` 服务 `client/dist`（详见母 plan §3.1.1）
   - SPA history fallback（详见母 plan §3.1.2）
   - `server/src/routes/auth.js:204` + `:371` Vercel 域名硬编码 fallback 移除（详见本 plan §3.4）

### 3.4 顺手发现的 Stage 1 隐患

> 来源：§3.1 代码核查时顺手发现，**不在 Stage 0 范围内修复**，登记到本节供 Stage 1 子 plan 派生时纳入改动清单。

**问题**：`server/src/routes/auth.js` 把 Vercel 旧域名硬编码作 `ctx.headers.origin` 缺失时的 fallback：

| 位置 | 代码 | 影响 |
|---|---|---|
| `routes/auth.js:204` | `redirectTo: \`${ctx.headers.origin || 'https://client-inky-two.vercel.app'}/reset-password\`` | 忘记密码邮件回流 |
| `routes/auth.js:371` | `const redirectOrigin = ctx.headers.origin || 'https://client-inky-two.vercel.app'` | 改邮箱确认邮件回流 |

**风险**：

- 当请求 **缺失 `Origin` header** 时（服务端代理、curl 直调、少数浏览器场景），fallback 域名生效
- Stage 1 删 Vercel 项目后，触发 fallback 的用户会被引导到"已下线"的 Vercel 站
- 即使 Vercel 项目未删，邮件中的链接也会绕过 Zeabur 同源架构（CSRF Origin 校验语义被破坏）

**Stage 1 处置（待用户在 Stage 1 子 plan 拍）**：

- (a) **改为 Zeabur 域名 fallback** — 安全但仍有"硬编码域名"代码味
- (b) **改为抛 400 错误** — 缺失 Origin 暴露而非兜底；最严格
- (c) **改为从环境变量 `PUBLIC_SITE_URL` 读** — 配置驱动；推荐

**结论**：登记为 Stage 1 子 plan **必含改动项**；不在 Stage 0 修。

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
