# Railway → Zeabur 后端平台迁移（紧急 infra plan）

> 创建：2026-05-18
> 状态：**待执行** — 等用户确认是否走紧急例外开工
> 母 plan：无（独立 infra 紧急 plan，非平台化重构子 plan）
> 主分支：`develop`
> 预计工时：1-2 天落地 + 1-2 周观察
> 模型主力：用户 ~60%（Zeabur / Vercel UI、env 录入、域名 DNS、付款）/ Claude Code ~40%（vercel.json 改动 + 文档 + PR）
>
> **AGENTS.md 准入风险等级：高**
>
> 理由：
> - 部署平台切换（影响 cookie / CSRF / Supabase 调用延迟）
> - 生产环境变量从 Railway 搬到 Zeabur（敏感值 handling）
> - 修改 `client/vercel.json` 触发 Vercel 生产部署
> - 影响用户登录态（session 内存存储 + 平台切换时全体踢出登录）
>
> 必须按 AGENTS.md「功能与变更准入标准」高风险流程：方案 + 用户确认 + 测试 / 回滚 / 安全影响说明全部到位后才执行。
>
> **前置依赖**：
> - 用户对"走紧急例外暂停 Phase 1"决策确认 ✅（2026-05-18 用户口头确认）
> - Zeabur 账号已注册 ✅（用户 2026-05-18 完成）
> - Zeabur 充值方式：微信 / 支付宝 ✅
> - Phase 1 已暂停（见 [`phase-1-monorepo-migration.md`](./phase-1-monorepo-migration.md) §前置阻塞）
> - AGENTS.md 软冻结"已知例外"已登记本 plan

---

## 背景

**触发原因**：Railway Trial $5 credit 即将耗尽，用户无国际信用卡，无法升级 Hobby 订阅，后端服务面临断服风险。

**为什么 Zeabur**：
- 华人团队，支持**支付宝 / 微信**付款（解决无信用卡问题）
- Developer Plan $5/月含 $5 免费额度，与 Railway Hobby 等价
- 部署体验最接近 Railway（git push → 自动构建 → 上线）
- Node.js / Koa 直接跑，无需改架构（不是 serverless）
- 海外节点可选，无需 ICP 备案，跟 Railway 一样

**为什么不是其他选项**：
- 腾讯云 CloudBase：强制 serverless 架构，要重写 Koa
- 阿里云轻量 VPS：自运维 + 国内节点要备案
- ClawCloud Run：2026-05-11 停服
- Render Free：要先做 session 持久化改造（变量更多）

**为什么现在做、而不是 Phase 1 后**：
- 现在做：只改 `vercel.json` rewrite URL + root dir = `server/`（现状）
- Phase 1 后做：rewrite URL + root dir = `apps/api/`（与 Phase 1 改造重叠，撞车风险大）
- 业务连续性 > 工程化改造

## 🎯 本次只做什么

把后端运行环境从 Railway 切到 Zeabur，**保持现有分支跟踪关系**（Zeabur 跟 `develop`，等同 Railway 现状）。

## ❌ 明确不做什么

- ❌ 不改任何业务代码（仅改 `client/vercel.json` rewrite + 文档）
- ❌ 不做 session 持久化改造（独立 plan，迁完之后做）
- ❌ 不做 rate limiter 迁 Redis（同上）
- ❌ 不做 develop/main 分支对齐（独立 plan：[`ci-deploy-gating-and-branch-alignment.md`](./ci-deploy-gating-and-branch-alignment.md)，迁完之后做）
- ❌ 不动 Supabase 任何配置
- ❌ 不动 GitHub Actions / branch ruleset
- ❌ 不立刻删 Railway service（保留 1-2 周作为热备）
- ❌ 不在 Zeabur 上同时开 staging env（保持单 env，跟当前 Railway 一致；staging 留 ci-deploy-gating plan）

---

## 关键风险与缓解

| 风险 | 影响 | 缓解 |
|---|---|---|
| 节点位置选错导致 Supabase 延迟暴涨 | 用户感觉变慢 | A1 步骤强制选最靠近 Supabase 区域的节点 |
| 切流后 cookie/CSRF 配置不对 | 全体登录失败 | Phase C 用 Vercel preview 完整 E2E 后才切 prod |
| Zeabur redeploy 清空 session | 全体用户被踢出 | 已知风险，记录到 plan 未覆盖风险；后续独立 plan 解决 |
| Railway 急停导致没有回滚目标 | 出问题无法立即恢复 | Phase E5 明确"1-2 周观察期内不停 Railway" |
| 软冻结违规改 `vercel.json` 撞 Phase 1 迁移分支 | 迁移分支需三方 merge | Phase 1 已暂停，迁移分支不动；恢复时统一处理 |
| 敏感 env 值在 chat/log/PR 中泄漏 | 密钥泄漏 | B4 步骤强制在 Zeabur secret 面板手动输入，不输出值 |

---

## Phase A：迁移前准备（零风险，可立即做）

- [ ] **A1** Zeabur 节点选择：查 Supabase 项目所在区域（看 pooler URL），Zeabur 选同区域节点
- [ ] **A2** 整理环境变量清单：对照 `docs/environment.md` 列出必须项（**只列名，不回显值**）
- [ ] **A3** 确认 `server/package.json#engines.node` 与 `.nvmrc`；若 `.nvmrc` 缺失，单独 PR 补
- [ ] **A4** 确认 `server/package.json#scripts.start` 启动命令
- [ ] **A5** 备份 Railway 当前配置截图（service settings、env vars 名称列表、最后一次 deploy log）

## Phase B：Zeabur 端搭建（无生产影响）

- [ ] **B1** Zeabur 创建 Project
- [ ] **B2** 关联 GitHub repo `wang-home`
- [ ] **B3** 创建 Service：
  - Type: Git
  - Branch: `develop`（与现有 Railway 一致）
  - Root directory: `server/`
  - Build / Start：默认 Nixpacks，必要时手动指定 `npm install` + `npm start`
- [ ] **B4** 录入环境变量（**严禁明文出现在 chat / PR / log**，在 Zeabur secret 面板手动输入）：
  - `SESSION_SECRET`
  - `SUPABASE_URL`
  - `SUPABASE_ANON_KEY`
  - `ALLOWED_ORIGINS`（临时同时含：Vercel prod 域名 + Vercel preview 通配 + Zeabur `*.zeabur.app` URL）
  - `NODE_ENV=production`
  - 其他业务变量按 `docs/environment.md`
  - **不需要** `PORT`（Zeabur 自动注入）
  - **不需要** `SUPABASE_SERVICE_ROLE_KEY`（当前代码仅用 anon key + RLS，未调用 service role）
- [ ] **B5** 首次部署，观察 build log → service 启动 log
- [ ] **B6** 健康检查：访问 `https://<zeabur-url>/api/health`（或现有 health endpoint）确认 200
- [ ] **B7** 绑定 Zeabur 自定义子域名（如 `api-zeabur.<your-domain>`）+ HTTPS 自动签发；便于回滚切流量

## Phase C：联调验证（用 Vercel preview，不动生产）

- [ ] **C1** 本地临时改 `client/vite.config.js` dev proxy target 指向 Zeabur URL，手测：
  - POST `/api/auth/register`
  - POST `/api/auth/login` → cookie 是否带 `HttpOnly Secure SameSite=Lax`
  - GET 登录态接口 → session 持久化
  - POST `/api/game-sessions/start` → CSRF Origin 通过
  - POST 提交分数 → leaderboard 更新
  - 刷新页面登录态不丢
- [ ] **C2** E2E 跑通：`npm run test:e2e --workspace=client`
- [ ] **C3** Supabase 延迟基线对比（DevTools Network TTFB）
- [ ] **C4** Zeabur 日志面板观察异常

## Phase D：生产切换（高风险，分两步）

### D1：develop 切流（Vercel preview 走 Zeabur）

- [ ] **D1.1** 修改 `client/vercel.json` rewrite destination：Railway URL → Zeabur 自定义域名（**不用** `*.zeabur.app`）
- [ ] **D1.2** Push 到 `claude/infra-emergency-zeabur-switch` 分支 → 开 PR → 标签 `infra/emergency`
- [ ] **D1.3** PR 合 develop → Vercel preview 自动部署
- [ ] **D1.4** 完整 E2E 验证 preview
- [ ] **D1.5** 观察 24 小时无报错

### D2：main 切流（真正生产切换）

- [ ] **D2.1** develop → main PR
- [ ] **D2.2** Vercel production deploy 完成
- [ ] **D2.3** 立即手测生产域名（登录 / 提交分数 / 排行榜）
- [ ] **D2.4** Railway service **不停**，保留作为热备
- [ ] **D2.5** 移除 `ALLOWED_ORIGINS` 中临时加的 Vercel preview 通配

## Phase E：迁移后收尾（观察期 ≥ 1 周后做）

- [ ] **E1** 更新 `docs/project-context.md`：后端部署平台 Railway → Zeabur
- [ ] **E2** 更新 `docs/ARCHITECTURE.md` §1 标题与正文
- [ ] **E3** 更新 `docs/environment.md`（删 Railway-specific 引用）
- [ ] **E4** 删除 / 归档 Railway 部署相关文档片段
- [ ] **E5** Railway 上停服并删除 service（**最早 D2.3 后 14 天**）
- [ ] **E6** 更新 `AGENTS.md` "部署与上线"章节里的 Railway 引用 → Zeabur
- [ ] **E7** 移除 `AGENTS.md` Phase 1 软冻结"已知例外"中 Zeabur 条目
- [ ] **E8** 更新 [`phase-1-monorepo-migration.md`](./phase-1-monorepo-migration.md) §前置阻塞 → 解除阻塞
- [ ] **E9** 更新 [`ci-deploy-gating-and-branch-alignment.md`](./ci-deploy-gating-and-branch-alignment.md)：Railway dashboard 步骤 → Zeabur dashboard

---

## 🔙 回滚预案

| 阶段 | 触发条件 | 回滚动作 | 耗时 |
|---|---|---|---|
| Phase A-C | 任何异常 | 不做任何 prod 变更（生产未切） | 0 |
| Phase D1 后 | preview 异常 | revert `vercel.json` commit → push | 3-5 分钟 |
| Phase D2 后 | 生产异常 | revert + 合 main → Vercel 自动重部 | 5-10 分钟 |
| Phase E5 后 | Railway 已删 | 重建 Railway service（极慢） | 1-2 小时 |

**铁律**：E5（删 Railway）必须放在最后，至少 D2.3 后 14 天。

---

## ⚠️ 未覆盖风险（已知，本 plan 不解决）

1. **Session 内存存储**（`koa-session` MemoryStore + `ARCHITECTURE.md` §2、§7）：Zeabur redeploy/restart/scale 会清空 → 全体用户被踢出登录。后续独立 plan 解决（迁 session 到 Supabase / Redis）。
2. **Rate limiter 内存存储**（`ARCHITECTURE.md` §7）：同上，重启清零；单实例下不致命。
3. **DNS 切换缓存**：若 Railway 配过自定义域名，DNS TTL 期内可能解析到旧后端。建议 Phase A 前先把 Railway 自定义域名 TTL 降到 60s。
4. **Phase 1 monorepo 迁移撞车**：Phase 1 恢复时，root directory 从 `server/` 改成 `apps/api/`，需在 Zeabur dashboard 同步改。已在 phase-1 plan §前置阻塞 "恢复时必须重审" 列出。
5. **Railway `SESSION_SECRET` 重复条目**：Phase A 截图显示 Railway Variables 面板 `SESSION_SECRET` 出现两行，用户验证两个值一致（推测为 Railway UI 历史录入 artifact）。Phase B4 录入 Zeabur 时只写一次 `SESSION_SECRET`，使用 Railway 当前生效值。若 Phase D1 切流后出现登录态异常，怀疑此值有歧义，需回 Railway Raw Editor 二次核对。
6. **Zeabur cold start 首请求超时**（C1 验证时发现）：容器在低流量 idle 期可能 scale-to-zero 或进入 cold 状态，第一次请求超过 10s 超时；第二次 ~2.7s 正常。Developer Plan 是否常驻、idle 阈值多少、能否关闭 scale-to-zero 等待用户后续在 Zeabur dashboard 核实。**对 Phase D 影响**：D1.4 preview E2E 第一次请求要允许重试；D2.3 prod 手测前先 curl warmup 一次。**长期方案**：独立 plan 加 health-check ping 或 Cron warmup，本 plan 不解决。

---

## 🔭 后续衔接计划（本 plan 完成后）

> 本 plan 仅做"业务连续性优先"的平台切换，以下事项**明确不在本 plan 范围**，由后续独立 plan 推进。在此登记是为了**留路标**：D2 切流稳定后不要忘记继续推进对齐 / 持久化 / 冷启动等收尾工作。

| # | 事项 | 关联 plan | 启动条件 | 备注 |
|---|---|---|---|---|
| 1 | **前后端分支对齐**：`develop` 跟 staging Zeabur Service / `main` 跟 prod Zeabur Service + Wait for CI 门控 | [`ci-deploy-gating-and-branch-alignment.md`](./ci-deploy-gating-and-branch-alignment.md) | 本 plan **E9 完成**（把该 plan 里的 Railway dashboard 步骤替换为 Zeabur dashboard 步骤）+ **D2 切流稳定 ≥7 天** | Zeabur 端实现首选"同 Project 两个 Service"（`api-prod` 跟 main / `api-staging` 跟 develop），各一套 env vars 与 URL；Developer Plan 含 $5 额度，两 Service 共用，预期不超额 |
| 2 | **Session 持久化**（koa-session MemoryStore → Supabase / Redis） | **观察项 — 暂不立 plan**（2026-05-20 brainstorming 决策） | 任一触发：(a) 真实用户上报"莫名其妙被登出" ≥ 1 次/周；(b) Zeabur idle 阶段确认 kill 进程导致非 redeploy 重启 ≥ 1 次/天；(c) develop merge 频率上升到每天 ≥ 1 次且明显影响在线用户；(d) 引入需要长期凭证下发 / service-role token 的功能 | 见 §未覆盖风险 #1 + §决策日志 2026-05-20 "followup #2 #3 降级"行 |
| 3 | **Rate limiter 持久化** | **观察项 — 暂不立 plan**（2026-05-20 brainstorming 决策） | 任一触发：(a) 日志出现可疑 brute force / 枚举 / 滥用尝试 ≥ 1 次/天；(b) 部署架构升到多实例（horizontal scale）；(c) 用户上报"明明没乱点却被限流"提示单实例 limiter 被绕过 | 见 §未覆盖风险 #2 + §决策日志 2026-05-20 "followup #2 #3 降级"行 |
| 4 | **Cold start 缓解**（health ping / Cron warmup） | **观察项 — 暂不立 plan**（2026-05-20 brainstorming 决策） | 任一触发：(a) 日均 cold start ≥ 1 次；(b) 真实用户反馈"打开页面慢"；(c) 排行榜冲分场景出现首请求掉分；(d) Zeabur 暴露 always-on / 关 scale-to-zero 开关 | 见 §未覆盖风险 #6 + §决策日志 2026-05-20 "followup #4 降级"行 |
| 5 | **Phase 1 monorepo 迁移恢复** | [`phase-1-monorepo-migration.md`](./phase-1-monorepo-migration.md) | 本 plan **E8 完成**（解除阻塞）+ Zeabur 稳定 ≥7 天 | 恢复时需 Zeabur dashboard 改 Root Directory `server/` → `apps/api/`（见 §未覆盖风险 #4） |

**为什么把这些事拆出来做、不在本 plan 一并解决**：

- 本 plan 触发原因是 Railway 即将断服（业务连续性），核心目标是**最小变更下让后端在新平台跑起来**
- 一次只动一个变量（plan §决策日志 2026-05-18 第 2 行）：平台切换 / 分支对齐 / 持久化 / 容量调优是四件独立的工程改造，混在一起出问题难定位、回滚边界不清
- 现阶段单 Service 跟 `develop` 与切换前 Railway 现状一致，**没有功能性退步**；后续衔接是"从持平到更好"的工程化改进

---

## 📦 PR 拆分

> 实际推进中产生了若干计划外的小 PR（Phase A 信息收集驱动），整体仍维持"一次 PR 一件事"。

| PR | 分支 | 内容 | 标签 | 状态 |
|---|---|---|---|---|
| 1 | `claude/docs-zeabur-migration-prep` | 本 plan + phase-1 plan 暂停块 + AGENTS.md 例外条目 | `docs` | ✅ [#104](https://github.com/pwangming/wang-home/pull/104) 已合 |
| 2 | `claude/docs-zeabur-plan-fix-env` | §B4 env 变量名修订（Phase A2 触发） | `docs` | ✅ [#105](https://github.com/pwangming/wang-home/pull/105) 已合 |
| 3 | `claude/infra-emergency-zeabur-nvmrc` | 新增 `.nvmrc=20`（Phase A3 衍生，软冻结紧急例外） | `infra/emergency` | ✅ [#106](https://github.com/pwangming/wang-home/pull/106) 已合 |
| 4 | `claude/docs-zeabur-phase-a-log` | Phase A §执行记录填表 + 决策日志补 Tokyo + 未覆盖风险补 SESSION_SECRET 重复条目 | `docs` | ✅ [#107](https://github.com/pwangming/wang-home/pull/107) 已合 |
| 5 | `claude/docs-zeabur-phase-b-log` | Phase B §执行记录填表 B1-B7 + 决策日志补"跳过 B7 自定义域名" | `docs` | ✅ [#108](https://github.com/pwangming/wang-home/pull/108) 已合 |
| 6 | `claude/docs-zeabur-phase-c-log` | Phase C §执行记录 C1 填表 + C2/C3/C4 标跳过 + 未覆盖风险补 cold start + 决策日志补"跳过 C2/C3/C4" | `docs` | ✅ [#109](https://github.com/pwangming/wang-home/pull/109) 已合 |
| 7 | `claude/infra-emergency-zeabur-switch` | 只改 `client/vercel.json` rewrite（Phase D1.1） | `infra/emergency` | ✅ [#110](https://github.com/pwangming/wang-home/pull/110) 已合 |
| 8 | `claude/docs-zeabur-phase-d1-log` | Phase D1 §执行记录填表 D1.1-D1.5 + 启动 24h 观察期 | `docs` | ✅ [#111](https://github.com/pwangming/wang-home/pull/111) 已合 |
| 9 | `claude/docs-zeabur-followup-branch-alignment` | 新增 §🔭 后续衔接计划（分支对齐 / session 持久化 / rate limiter / cold start / Phase 1 恢复 5 条路标） | `docs` | ✅ [#112](https://github.com/pwangming/wang-home/pull/112) 已合 |
| 10 | `develop`（D2.1 弃用） | 标准 release develop → main，撞 squash-only ruleset + CI 不触发 | `release` | ❌ [#113](https://github.com/pwangming/wang-home/pull/113) 已关闭（被 #115 替代） |
| 11 | `claude/release-zeabur-sync-main-into-develop` | D2.1 中间尝试：merge main into develop 解 #113 冲突。squash 摔掉拓扑，未解决问题 | `chore` | ⚠️ [#114](https://github.com/pwangming/wang-home/pull/114) 已合（无实际效果，留作历史记录） |
| 12 | `claude/release-prep-zeabur` | D2.1 最终路径：从 main 切分支 merge develop，等价 release | `release` | ✅ [#115](https://github.com/pwangming/wang-home/pull/115) 已合 main，commit `b78f0a9` |
| 13（本 PR） | `claude/docs-zeabur-phase-d2-log` | Phase D2 §执行记录填表 D2.1-D2.4（D2.5 待 origin list 确认）+ §决策日志补 2026-05-20 两行 + §PR 拆分表更新 | `docs` | 进行中 |
| 14 | `claude/docs-zeabur-migration-cleanup` | Phase E 文档清理（迁移稳定后） | `docs` | 待开 |

---

## 📋 执行记录

> 按 `AGENTS.md` 战术子 plan 执行记录强制：每个 step 完成立即填表，不批量回填、不省略执行人。

| Step | 时间 | 执行人 | 说明 / 链接 |
|---|---|---|---|
| A1 节点选择 | 2026-05-18 | 用户 | Tokyo（对齐 Supabase 项目区域，消除跨区 RTT） |
| A2 env 清单 | 2026-05-18 | Claude Code | grep `server/src/**` + `server/.env.example`：`SESSION_SECRET` / `SUPABASE_URL` / `SUPABASE_ANON_KEY` / `ALLOWED_ORIGINS` / `NODE_ENV`；`PORT` 由 Zeabur 自动注入。发现 plan §B4 草稿名字错误，触发修订 [PR #105](https://github.com/pwangming/wang-home/pull/105) |
| A3 Node 版本确认 | 2026-05-18 | Claude Code | 仓库原无 `.nvmrc` / `engines.node`，CI 用 Node 20。补丁 [PR #106](https://github.com/pwangming/wang-home/pull/106) 锁定 Node 20，本地 / CI / Zeabur 三方对齐 |
| A4 启动命令确认 | 2026-05-18 | Claude Code | `node src/index.js`（ESM，`server/package.json#scripts.start`），Zeabur Nixpacks 默认检测即可，Root Directory 设 `server/` |
| A5 Railway 配置备份 | 2026-05-18 | 用户 | 截图本地保存（`Railway环境变量.png`）；7 条变量去重后 6 项与 A2 吻合；发现 `SESSION_SECRET` 在 Railway 显示两次但用户确认值一致（见 §未覆盖风险 #5） |
| B1 Zeabur Project 创建 | 2026-05-19 | 用户 | Tokyo region 创建 project（沿用 A1 决策） |
| B2 关联 GitHub | 2026-05-19 | 用户 | 关联 `pwangming/wang-home` via Zeabur GitHub App |
| B3 Service 创建 | 2026-05-19 | 用户 | Type=Git / Branch=`develop` / Root Directory=`server/`；初次误走 Zeabur "Arbitrary Git URL" 入口报 `gitURL is required for arbitrary git service`，改走 GitHub App 入口后成功 |
| B4 env 录入 | 2026-05-19 | 用户 | 录入 `SESSION_SECRET` / `SUPABASE_URL` / `SUPABASE_ANON_KEY` / `ALLOWED_ORIGINS` / `NODE_ENV=production`；首次录后发现需要二次修订，重录后 **Restart** 容器生效；`ALLOWED_ORIGINS` 内容完整性留 C1 实际登录流程验证 |
| B5 首次部署 | 2026-05-19 | Zeabur | B3 创建 Service 自动触发；Nixpacks 检测 `server/package.json` 成功，`npm start` = `node src/index.js` 启动监听 |
| B6 健康检查 | 2026-05-19 | Claude Code | `curl https://wang-home-api.zeabur.app/api/health` → HTTP/2 200 `{"status":"ok"}`；HSTS / X-Frame-Options / X-Content-Type-Options 安全头齐 |
| B7 自定义域名绑定 | 2026-05-19 | — | **跳过 / 延后**（见 §决策日志 2026-05-19 行）；D1.1 vercel.json rewrite 直接使用 `wang-home-api.zeabur.app` |
| C1 本地 proxy 验证 | 2026-05-19 | Claude Code | **改走 curl 套件**（非 plan 字面"改 vite.config.js"路径，理由：本地 dev HTTP + Zeabur prod `cookie.secure=true` 浏览器拒存，价值低；详见 §决策日志 2026-05-19 第 2 行）。curl 验证结果全部通过：CORS allow（Vercel prod origin 回 `Access-Control-Allow-Origin` + `allow-credentials: true`）/ CORS deny（恶意 origin 不回 ACAO 头）/ GET `/api/leaderboard` 200 真实数据（验证 Supabase 数据库通路）/ POST `/api/auth/login` 用恶意 Origin → 403 `CSRF validation failed: origin not allowed`（验证 CSRF 中间件）/ 用 Vercel Origin + 错凭证 → 401 `Invalid login credentials`（验证 Supabase Auth 通路）。**留 D1.4 验证**：浏览器 HTTPS 场景下的 cookie 持久化 / 完整登录-游戏-提交分数流程 / 刷新页面登录态。**新发现风险**：cold start（见 §未覆盖风险 #6） |
| C2 E2E | 2026-05-19 | — | **跳过 / 留 D1.4**（见 §决策日志 2026-05-19 第 2 行）。本地 Playwright 默认 BASE_URL `http://localhost:5173`，跑的是本地 dev server，不会真打 Zeabur；改 BASE_URL 又踩 HTTPS dev 配置。D1.4 在 Vercel preview HTTPS 上跑 E2E 等价且更稳 |
| C3 Supabase 延迟基线 | 2026-05-19 | — | **跳过 / 留 D1.4**（见 §决策日志 2026-05-19 第 2 行）。冷启动后 leaderboard 2.7s、Vercel preview DevTools Network TTFB 留 D1.4 测，更接近用户真实路径 |
| C4 日志面板检查 | 2026-05-19 | — | **跳过 / 留 D1.4**。curl 套件期间未主动拉 Zeabur Service Logs；从"超时请求 /api/health 仍 200 + 第二次 2.7s 秒回"的行为推断 cold start 来源于 Zeabur 边缘层 idle/scale（非容器内挂），无 stack trace 价值。D1.4 preview E2E 期间若有异常再开 logs 排查 |
| D1.1 vercel.json 改动 | 2026-05-19 | Claude Code | `client/vercel.json` rewrite destination 单字符串替换：`https://kinetic-arcade-server-production.up.railway.app/api/:path*` → `https://wang-home-api.zeabur.app/api/:path*`（commit `e1d6176`） |
| D1.2 PR 创建 | 2026-05-19 | Claude Code | [PR #110](https://github.com/pwangming/wang-home/pull/110) 开 base=`develop`，label `infra/emergency`，auto-merge squash + delete-branch；push 过程中遇本地 fake-ip 代理 + HTTP/2 多次 TCP timeout 134s，用 `git -c http.version=HTTP/1.1 -c http.postBuffer=524288000 push` workaround 成功 |
| D1.3 合 develop | 2026-05-19 11:42 | GitHub auto-merge | CI 全过 → auto-merge squash 触发；merge commit `54d6c80f`；Vercel preview 自动部署成功（branch alias `https://client-git-develop-wangwang4467-1105s-projects.vercel.app/`，单 commit deploy URL `https://client-r4xhgya5d-wangwang4467-1105s-projects.vercel.app`）。⚠️ preview 启用 Vercel Deployment Protection（SSO），访问需 Vercel 账号 |
| D1.4 preview E2E | 2026-05-19 | 用户 | 浏览器在 Vercel preview branch alias 完成 E2E 验证（登录 + cookie 行为 + 完整游戏流 + 提交分数 + 排行榜更新 + 刷新登录态保持），未发现异常 |
| D1.5 24h 观察 | 2026-05-19 启动 | 用户 | 24h 观察期已启动；到期前**不开 D2 main PR**；观察窗口：Zeabur Service Logs 异常 / Vercel preview 异常 / 用户上报登录态异常。发现问题按 §回滚预案 Phase D1 行执行（revert vercel.json commit + push，3-5 分钟生效） |
| D2.1 develop → main PR | 2026-05-20 | Claude Code + 用户 | 标准路径 [PR #113](https://github.com/pwangming/wang-home/pull/113)（base=main / head=develop）撞 develop ruleset 强制 squash-only + GITHUB_TOKEN squash 产物不触发 push event CI，10 文件冲突无法解。中间尝试 [PR #114](https://github.com/pwangming/wang-home/pull/114)（merge main into develop）被 squash 摔掉多 parent 拓扑仍 CONFLICTING。最终走**等价反向路径**：从 main 切 `claude/release-prep-zeabur` + `git merge origin/develop` 解冲突取 develop 版本 → [PR #115](https://github.com/pwangming/wang-home/pull/115) base=main → 用户手动 squash merge `b78f0a9`。`git diff origin/develop main` 工作树为空（等价）。详见 §决策日志 2026-05-20 |
| D2.2 Vercel prod deploy | 2026-05-20 14:18 | Vercel auto | PR #115 合 main 后自动触发；deployment `dpl_8U9tcrZVQwfihgedJuTKXMeT3Vkr` Ready 16s 部署；URL `https://client-mjtjt5hf1-wangwang4467-1105s-projects.vercel.app`（带 SSO 保护）；生产 alias `https://client-inky-two.vercel.app`（公开访问） |
| D2.3 prod 手测 | 2026-05-20 | Claude Code + 用户 | **后端联通验证（Claude Code curl）**：(a) 直接打 Zeabur `wang-home-api.zeabur.app/api/health` cold start 首次 30s 超时、warmup 后 1.66s HTTP 200；(b) 经 Vercel prod alias `client-inky-two.vercel.app/api/health` 走 `/api/*` rewrite → Zeabur 3.5s HTTP 200 `{"status":"ok"}`。**Cold start idle 窗口很短**（warmup 完成后 30s 不到容器又 idle），与 §未覆盖风险 #6 一致，未恶化为生产阻塞。**浏览器 E2E（用户）**：登录 / 游戏 / 排行榜大致测过未发现问题 |
| D2.4 Railway 保留状态 | 2026-05-20 | 用户 | Railway production env 保持运行（不动即满足），作 14 天回滚目标。**E5 最早删除日期 = 2026-06-03** |
| D2.5 ALLOWED_ORIGINS 清理 | 2026-05-20 | 用户 | 用户回顾确认 B4 录入的 ALLOWED_ORIGINS 实际是 `https://client-inky-two.vercel.app,https://client-*-wangwang4467-1105s-projects.vercel.app`（main production alias + personal scope 通配覆盖 preview branch alias `client-git-*-...` + deployment-specific URL `client-<hash>-...`），**未加过比 plan 预期更宽的 `*.vercel.app` 全平台通配**。plan 原文"移除临时加的 Vercel preview 通配"基于错误假设，**D2.5 实际无需操作**，标完成 |
| E1-E9 文档收尾 | | | |

---

## 📝 决策日志

| 日期 | 决策 | 决策人 | 理由 |
|---|---|---|---|
| 2026-05-18 | 选 Zeabur Developer Plan 而非 Free Plan | 用户 | Free 自动休眠 + 0 自定义域名 + 仅 free region，不满足生产后端要求 |
| 2026-05-18 | 平台切换与分支对齐拆开做（本 plan 不做对齐） | 用户 | 一次只动一个变量；对齐留 ci-deploy-gating plan |
| 2026-05-18 | 走 AGENTS.md 软冻结"紧急例外"，Phase 1 暂停 | 用户 | 业务连续性 > 工程化改造 |
| 2026-05-18 | 保持 Zeabur 跟 develop（不切到 main） | Claude 建议、待用户确认 | 与 Railway 现状一致，减少切换变量 |
| 2026-05-18 | A1 Zeabur region 选 Tokyo | 用户 | Supabase 项目位于 Tokyo，部署同区域消除 backend↔Supabase 跨区 RTT |
| 2026-05-18 | 补 `.nvmrc=20` 走 Phase 1 软冻结紧急例外 | Claude 建议 + 用户确认 | A3 信息收集发现 Node 版本无锁；Zeabur Nixpacks 默认拉最新 LTS（可能 22）会跟 CI Node 20 漂移 |
| 2026-05-19 | 跳过 B7 自定义域名绑定，D1.1 vercel.json rewrite 直接使用 `wang-home-api.zeabur.app` | 用户决策 + Claude Code 建议 | 业务连续性优先，先把流程跑通；回滚靠 plan §回滚预案现有的 `vercel.json` revert 路径（3-5 分钟）即够；将来真要换平台/根域名时再补 B7 |
| 2026-05-19 | C1 改走 curl 套件、C2/C3/C4 跳过并入 D1.4 | 用户决策 + Claude Code 建议 | plan §C1 字面是"本地改 vite.config.js dev proxy"，但本地 dev `http://localhost:5173` + Zeabur prod `cookie.secure=true` → 浏览器拒存 Secure cookie，会出现假性登录失败；配 vite HTTPS dev 又无 D1.4 验证之外的增量价值。curl 已覆盖 backend 链路（CORS/CSRF/Supabase 数据/Supabase Auth）；浏览器 cookie 行为留 D1.4 在 Vercel preview HTTPS 上验证更接近真实路径 |
| 2026-05-20 | D2.1 弃用 PR #113，改用从 main 切分支 merge develop 的等价路径（PR #115） | 用户决策 + Claude Code 建议 | 走标准 develop → main release PR (PR #113) 撞两个 GitHub 行为：(1) develop ruleset `allowed_merge_methods: ["squash"]` 强制 squash，merge commit 多 parent 拓扑被摔掉（PR #114 实验已验证：squash 后 PR #113 仍 CONFLICTING）；(2) GITHUB_TOKEN 触发的 squash 产物**不触发 push event 的 workflow runs**（GitHub 安全设计防 workflow 递归），develop tip 上 `1f6eb76` check_runs 为空，PR #113 head 永远跑不了 5 required checks。**等价反向路径**：从 main 切 `claude/release-prep-zeabur` + `git merge origin/develop` 解 10 冲突取 develop 版本 + 删 main 残留的 `dependabot-auto-merge.yml`（PR #52 已重命名）→ PR base=main + head=user push → CI 正常触发 → 用户手动 squash merge `b78f0a9`。最终 main tip 工作树跟 origin/develop 完全等价（diff stat 为空）。PR #113 / #114 关闭存档 |
| 2026-05-20 | Phase E5 删 Railway 时机 = 2026-06-03 | 用户决策 | D2.3 完成日 2026-05-20 + 14 天，按 plan §回滚预案"铁律"。Railway production env 保持运行 14 天，期间任何生产异常可 revert `b78f0a9` 回切 |
| 2026-05-20 | D2.5 标完成而非执行（plan 假设修正） | 用户决策 + Claude Code 建议 | plan 原文 D2.5 假设 B4 为支持 Vercel preview 而临时加了 `*.vercel.app` 全平台通配，D2 后需收紧。用户回顾确认 B4 实际录入的就是收紧后的目标值（`client-inky-two.vercel.app` + `client-*-wangwang4467-1105s-projects.vercel.app`），从未存在临时通配。Claude Code 在 D2 收尾过程中误以为 ALLOWED_ORIGINS 可能含 `*.vercel.app`，向用户提问确认后修正认知。D2.5 标完成（no-op） |
| 2026-05-20 | followup #4 (Cold start 缓解) 降级为"观察项"，暂不立 plan | 用户决策 + Claude Code 建议 | brainstorming 阶段评估后取消立 plan：(1) 个人项目低流量场景下 YAGNI——首请求 30s 对"博客冷门页面"级访问量可接受，不是商业产品流失杀手；(2) Zeabur dashboard 当前无 always-on / 关 scale-to-zero 开关，cold start 是平台"用低 idle 阈值换便宜计费"的产品定位，非 bug；(3) warmup ping 频率若 < idle 阈值 = 把容器一直点亮，可能吃光 $5 免费额度反推付费，反向风险；(4) 现阶段缺 Zeabur metrics 数据，无法合理拍 ping 频率；(5) AGENTS.md "Don't design for hypothetical future requirements" 准入标准。触发条件改为可观测信号（见 §🔭 #4 行启动条件），命中任一再升级为 plan |
| 2026-05-20 | followup #2 (Session 持久化) + #3 (Rate limiter 持久化) 同步降级为"观察项"，暂不立 plan | 用户决策 + Claude Code 建议 | 跟 #4 同一组 brainstorming 评估，保持 plan 内一致性。共同理由：个人项目 12h 太阳能路灯级访问量下两项都属于"为商业场景工程化"型改造，缺真实痛点驱动。**#2 Session 持久化**：现状代价 = 每次 develop redeploy 把当时在线用户踢出，但流量极低实际打扰人数接近 0；Railway 时代同样代码（in-memory koa-session）从未有人上报"莫名其妙被登出"。**#3 Rate limiter 持久化**：现状是单实例 in-memory limiter，攻击者要绕过需要多实例分片打或重启服务清零，目前部署架构是单实例、未出现可疑滥用日志，绕过路径不成立。两项触发条件改为可观测信号（见各自 §🔭 行启动条件），命中任一再升级为 plan |
