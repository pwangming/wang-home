# 平台与 spec 精简治理 Vision

> 创建：2026-05-22
> 状态：审查后待修订；修订完成并确认后再派生执行 PR
> 性质：母 plan，含部署精简（方案 A）+ docs/AGENTS.md 精简 + plans/audits 归档三条主线
> 失效条件：所有派生 PR 合并 develop + Vercel 项目下线 + 旧 plan 归档完成

## 0. 背景与目标

### 0.1 背景

- 当前架构 3 平台（Vercel + Zeabur + Supabase）+ 双 codebase（client + server）+ 双层 spec（AGENTS.md 252 行 + 13 份 docs/*.md 1733 行）
- 2026-05 完成 Railway → Zeabur 迁移；5 条 followup（cold start / session / rate limit / RLS / monitoring）已全部 defer
- platform-refactor-vision 母 plan + 4 个 phase 子 plan + monorepo 升级方向尚未启动
- 单人 + 单游戏 MVP + 单测试环境的体量，复杂度严重过载

### 0.2 目标

- **部署**：前后端统一到 Zeabur 单平台单服务，删 Vercel
- **文档**：13 份 docs → 4 份；AGENTS.md 252 → ≤140 行
- **计划**：归档不再启动的重构 / phase / CI / spec-debt 类 plan
- **CI/CD**：保留 lint + test + client build，单测试环境

### 0.3 硬约束

- Supabase 数据库 schema / RLS / Auth provider 不动；如 Zeabur 单域名切换需要，允许校准 Supabase Auth Site URL / Redirect URLs
- 现有功能行为不改（含当前 `koa-session` 实现、内存限流、Origin 校验等）
- platform-refactor-vision 中所有未启动子 plan 全部 defer / 归档
- 不引入新平台 / 新框架；Stage 1 仅允许新增 `koa-static` 作为静态资源服务依赖

---

## 1. 现状盘点

### 1.1 部署架构

| 层 | 当前 | 备注 |
|---|---|---|
| 前端 | Vue 3 SPA → Vercel | `client/vercel.json` rewrite `/api/*` → Zeabur |
| 后端 | Koa → Zeabur | 2026-05-20 完成 Railway 迁移 |
| DB / Auth | Supabase | 不动 |
| 跨平台同源 | 依赖 Vercel rewrite | 删 Vercel 后改同主机直发 |

### 1.2 Spec 体量

- `AGENTS.md` 252 行，含两段过期临时章节（Phase 1 软冻结、Spec 冻结）
- `docs/*.md` 顶层 13 份，共 1733 行
- AGENTS.md 与多份 docs 章节存在双层重叠（环境变量 / API / 安全 / 分支 / 部署 / AI 协作 / 测试 / 代码 / 清理 / MCP）
- 双层 spec 设计在当前体量上得不偿失

### 1.3 plans 目录

`docs/superpowers/plans/` 共 18 份：

| 类别 | 文件 | 处置 |
|---|---|---|
| 业务迭代 | 1.1 / 1.2 / 1.3 / 2.0 / 2.1 / 2.2 / 2.3 / 3 / 4 | 暂保留（业务方向未变） |
| 重构 vision + phase | platform-refactor-vision / monorepo-phase1-migration / phase-0-0 / phase-0-5 / phase-1-monorepo-migration | 归档 |
| CI 对齐 | ci-deploy-gating-and-branch-alignment | 归档 |
| 已执行迁移 | railway-to-zeabur-migration | 归档 |
| 文档清理 backlog | agents-doc-cleanup-remaining-tasks | 归档（执行 Stage 3 时确认无活动 backlog） |
| 索引 | README.md | 重写 |

### 1.4 audits

| 文件 | 处置 |
|---|---|
| spec-debt.md | 先迁移未关闭条目到新的 active audit / risk register；确认无活动项后归档 |
| system-design-audit.md | 归档（vision 输入快照，vision 归档同走） |

---

## 2. Stage 0：部署前事实校准

> 目的：先修正审查发现的事实与外部配置风险，再派生 Stage 1 部署 PR。Stage 0 不改业务行为。

### 2.1 必须确认

1. 确认当前 `koa-session` 未配置外部 store，按依赖默认行为为 cookie-based session；本 plan 不改变 session 存储实现。
2. 确认 Supabase Auth Site URL / Redirect URLs 是否覆盖 Zeabur 前端域名：
   - `/reset-password`
   - `/auth/callback?type=email_change`
   - `/auth/callback?type=signup`
3. 确认 Zeabur 单服务配置：
   - Root Directory：repo root
   - Build：安装 root workspace 依赖并构建 `client`
   - Start：启动 `server`
   - Port：使用 `process.env.PORT`

### 2.2 Stage 0 输出

- 派生 plan：`platform-slim-down-stage0-preflight.md`
- 输出 auth/session 事实校准记录，明确引用 `SD-002` 或后续 auth-session audit。
- 输出 Zeabur 单服务 build/start/root directory 决策。
- 输出 Supabase Auth URL 配置核查结果；如需改 dashboard，按高风险流程单独确认。

---

## 3. 方案 A 部署精简（Stage 1）

### 3.1 核心动作

1. Koa 加 `koa-static` 服务 `client/dist`
2. Koa 非 `/api/*` 路径回退 `index.html`（SPA history fallback）
3. Zeabur 服务配置改单服务：Root Directory 改 repo root；构建命令安装 workspace 依赖并跑 `npm run build --workspace=client`；启动命令启动 `server`；端口 `process.env.PORT`
4. 删 `client/vercel.json`
5. `ALLOWED_ORIGINS` 收口：仅 Zeabur 域名 + `http://localhost:3000`
6. `VITE_API_BASE` 概念删除；前端 API 默认固定走相对路径 `/api`
7. Vercel 项目下线（依 D7 决策选立刻删 / 暂停观察后删）

### 3.2 不动的内容

- 当前 `koa-session` 实现保留，不在本 plan 内改 session 存储；已知事实冲突见 `SD-002` / auth-session audit
- 内存限流器保留
- CSRF Origin 校验中间件保留
- Supabase Auth / RLS / 触发器保留
- 现有 Koa router 结构保留

### 3.3 验收

- `develop` push 后 Zeabur 拉单服务部署成功
- 直接访问 `/game` 返回 SPA，不 404
- 刷新 `/game`、`/reset-password`、`/auth/callback` 均正常 fallback 到 `index.html`
- `/api/health`、错误 API 路径不会被 SPA fallback 吞掉
- 静态资源 JS/CSS 正常加载，`Content-Type` 正确
- 登录 / 注册 / 登出 / 修改用户名 / 修改密码 / 忘记密码邮件回流 smoke test 通过
- 提分 / 排行榜 / 限流命中通过
- CI 保留 `lint` + `test-client` + `test-server` + `client build`；部署稳定观察期结束后再决定是否删 build
- 无 `vercel.json` / 无 Vercel preview URL 在文档引用

### 3.4 回滚

- 恢复 `client/vercel.json` 提交
- 在 Vercel 重建项目并指回 GitHub `develop`
- 还原 Zeabur 后端服务为只跑 Koa
- 回滚需要 30-60 分钟人工操作；建议 D7 选 "暂停 1-2 周后删"

---

## 4. docs 4 份合并方案（Stage 2）

### 4.1 目标结构

| 新文件 | 合并来源 | 预估行数 |
|---|---|---|
| `docs/architecture.md` | `ARCHITECTURE.md` + `environment.md` + `api-conventions.md` + `release-process.md` + `project-context.md` | 180-220 |
| `docs/workflow.md` | `development-workflow.md` + `testing-strategy.md` + `coding-style.md` + `cleanup-candidates.md` + `project-inventory.md` | 250-300 |
| `docs/ai-collaboration.md` | `ai-collaboration.md` + `ai-tooling.md`（**删模型分工章节**） | 160-200 |
| `docs/security.md` | `security-boundaries.md` + AGENTS 抽出的安全细则 | 120-150 |

### 4.2 `docs/architecture.md` 骨架

```
1. 项目概览          端口 / 技术栈 / Supabase 启停
2. 架构决策          认证 / CSRF / 排行榜 / RLS / 限流 / Profile 建档 / 视觉
3. 部署架构          Zeabur 单服务 + 单测试环境（develop → Zeabur）
4. 环境变量          local + Zeabur，单一变量表
5. API 约定          /api 命名 / router 结构 / helper / 错误响应
6. 发布与回滚        Zeabur 单环境流程 + 回滚步骤
```

### 4.3 `docs/workflow.md` 骨架

```
1. 任务前 checklist  git status / 分支前缀 / 风险等级判定
2. 分支与 PR         claude/<type>-<task> / Conventional Commits / auto-merge
3. CI                lint + test + client build
4. 测试策略          TDD 顺序 / 测试矩阵 / UI 实测要求
5. 代码规范          文件 800 / 函数 50 / 嵌套 4 / import 顺序 / console 禁令
6. 仓库清理          不可动文件清单、清理流程
7. 完成与汇报模板    本地自检命令 / 汇报格式
```

### 4.4 `docs/ai-collaboration.md` 骨架

```
1. 分工边界          Claude / Codex 各负责什么 + 默认不做项
2. 主驾驶协议        同时只有 1 个 AI 改仓库
3. 方案 / 交接 / 审查模板  四段式提案模板 / Codex 交接 / Codex 审查
4. 冲突仲裁          AI 间分歧由用户拍板
5. MCP / Skills 边界 只读 vs 写权限矩阵
6. 安全审查触发      认证 / 用户输入 / DB / 支付 改动后必做
```

> **删除**：原 `ai-collaboration.md` 的"模型分工策略（Opus / Sonnet / Minimax）"章节不进新文件

### 4.5 `docs/security.md` 骨架

```
1. 高风险操作清单      认证 / DB / 支付 / 密钥 / 生产数据
2. 高风险前置确认题    目标 / 影响 / 测试 / 回滚 / 剩余风险
3. 服务端校验铁律      不只依赖前端校验
4. 支付沙箱区分        sandbox/test/prod 隔离
5. 密钥与 .env 规则    不提交 / 不回显 / 占位符
6. 安全审查时机        哪些改动完成后必做
```

---

## 5. AGENTS.md 精简（Stage 2 同步）

### 5.1 保留章节（目标 ≤140 行）

```
0. 元规则
1. 文档读取规则           什么时候读哪份
2. 规范冲突处理           发现冲突必须立即提醒
3. 风险等级与准入标准     低 / 中 / 高三档 + 五题
4. 安全核心禁令（摘要）   详见 docs/security.md
5. 环境变量核心禁令（摘要） 详见 docs/architecture.md §4
6. API 访问核心禁令（摘要） 详见 docs/architecture.md §5
7. 分支 / 提交 / AI attribution
8. 部署与上线核心禁令（摘要） 详见 docs/architecture.md §6
9. 测试底线（摘要）       详见 docs/workflow.md §4
10. 代码规范底线（摘要）  详见 docs/workflow.md §5
11. MCP / Skills 边界（摘要） 详见 docs/ai-collaboration.md §5
12. 项目文件清理          不凭感觉删 / 一分支一目标
13. 任务完成 / 审查 / 提交
14. 文档索引（4 份 + plans + audits）
```

### 5.2 删除章节

| 章节 | 处置 | 理由 |
|---|---|---|
| Phase 1 monorepo 迁移软冻结 | 整段删 | 计划归档 |
| 重构期 Spec 冻结约束 | 整段删 | 重构归档 |
| AI 分工协作（核心）详细 | 缩为索引 | 详见 ai-collaboration.md |
| 部署与上线"当前 vs 目标架构"段 | 整段删 | 单平台单环境无对齐需要 |
| 详细文档索引长表 | 缩 | 改为 4 份 + plans + audits |

---

## 6. plans / audits 归档（Stage 3）

### 6.1 归档清单（mv 到 `docs/archive/`，加 `2026-05-22-` 前缀）

```
docs/superpowers/plans/platform-refactor-vision.md
docs/superpowers/plans/monorepo-phase1-migration.md
docs/superpowers/plans/phase-0-0-minimal-ci-gating.md
docs/superpowers/plans/phase-0-5-pre-migration-upgrades.md
docs/superpowers/plans/phase-1-monorepo-migration.md
docs/superpowers/plans/ci-deploy-gating-and-branch-alignment.md
docs/superpowers/plans/railway-to-zeabur-migration.md
docs/superpowers/plans/agents-doc-cleanup-remaining-tasks.md
docs/audits/spec-debt.md（需先迁移未关闭条目）
docs/audits/system-design-audit.md
```

### 6.2 README 重写

`docs/superpowers/plans/README.md` 去掉以下声明：

- "项目从此进入平台化重构期，下方既有迭代计划暂缓"
- Phase 战术子 plan 派生进度表
- 平台化重构 vision 相关引用

保留：业务迭代 plan 索引 + 执行顺序 + 依赖矩阵 + 审查修订记录

### 6.3 audits 目录

归档后保留空目录 + 占位 README（说明当前无活动审计快照）

### 6.4 `spec-debt.md` 归档前置

- `SD-002` 不得被直接归档丢失。
- 先将 `SD-002` 迁移到 auth-session audit 或新的 active risk register。
- 迁移后再归档 `spec-debt.md`；归档 PR 需在说明中列出迁移目标文件。

---

## 7. 待用户决策项

下表决策已于 **2026-05-22** 全部确认；具体落地 Stage 见每行末列。

| ID | 决策 | 已确认结果（2026-05-22） | 落地 Stage |
|---|---|---|---|
| D1 | `main` 分支保留 | 留快照不部署 | Stage 4 |
| D2 | `codeql.yml` 工作流 | 改 weekly schedule | Stage 4 |
| D3 | `develop-pr-auto-merge.yml` | 保留 | 不动作 |
| D4 | 业务 plan 1.x-4 | 全保留 | 不动作 |
| D5 | `spec-debt.md` 整文件 | Stage 2 重写 ARCHITECTURE 时一并修正 SD-002 描述事实，然后归档 | Stage 2 + Stage 3 |
| D6 | SD-002 处置 | 跟随 D5：Stage 2 顺手修正描述，不另起 auth-session audit | Stage 2 |
| D7 | Vercel 项目 | 暂停 1-2 周后删 | Stage 1 + 观察期 + Stage 4 |
| D8 | CI 范围 | 保留 lint + test + client build | 已是现状 |

---

## 8. 实施分阶段

每个 Stage 独立 PR，Stage 顺序不可乱（Stage 0 事实校准、Stage 1 改部署、Stage 2 改 spec、Stage 3 归档清理依赖 Stage 1/2 落地）。

### Stage 0：部署前事实校准

- 派生 plan：[`platform-slim-down-stage0-preflight.md`](./platform-slim-down-stage0-preflight.md) ✅ 已派生（2026-05-22）
- PR 标题：`docs(plans): preflight auth/session and Zeabur single-service migration`
- 验收见 §2.2 + 子 plan §4

### Stage 1：部署精简

- 派生 plan：`platform-slim-down-stage1-deploy.md`
- PR 标题：`refactor(deploy): unify frontend+backend to Zeabur single service`
- 验收见 §3.3，回滚见 §3.4

### Stage 2：AGENTS + docs 精简

- 派生 plan：`platform-slim-down-stage2-docs.md`
- PR 标题：`docs: collapse 13 docs to 4 + slim AGENTS.md to ≤140 lines`
- 验收：
  - 所有原 docs 文件 `git rm`
  - 4 份新文件无章节级重复
  - AGENTS.md 索引与新文件路径全部对齐
  - CLAUDE.md `@AGENTS.md` 导入仍有效
- 回滚：`git revert` 整 PR

### Stage 3：plans / audits 归档

- 派生 plan：`platform-slim-down-stage3-archive.md`
- PR 标题：`docs(plans): archive refactor/phase/audit plans no longer active`
- 验收：
  - §6.1 全部 mv 完成
  - README 重写完成
  - 全仓库无指向已归档文件的活引用（grep 验证）
- 回滚：`git revert` 整 PR

### Stage 4：决策项落地（依 D1-D8 拍板结果）

- 派生 plan：`platform-slim-down-stage4-decisions.md`
- 范围依用户决策结果定

---

## 9. 验收（Vision 整体）

- 平台从 3 个减到 2 个（Zeabur + Supabase）
- Spec 总量从 ~2000 行减到 ~700-900 行（减 55-65%）
- 单测试环境（develop → Zeabur）
- CI 至少保留 lint + test + client build
- 无指向已归档计划的活引用
- 现有功能行为零变化（auth / 排行榜 / 限流 / CSRF / RLS）

---

## 10. 风险与权衡

| 风险 | 影响 | 缓解 |
|---|---|---|
| 失去 Vercel CDN | 国内 / 亚太用户影响小；Zeabur 单区域承载静态 | 单测试环境无需 CDN |
| AGENTS 章节大改 | 旧 agent session 引用失效 | PR 描述说明 + commit message 完整 |
| 业务 plan 暂留 | 后续启动需重新确认 | D4 决策时一并 review |
| 回滚 Stage 1 重 | Vercel 项目重建需 30-60 分钟 | D7 选 "暂停后删"，1-2 周观察窗 |
| Memory 中存量记录失效 | 自动 memory 可能仍引用 vision / phase | Stage 3 后批量清理 memory 记录 |
| session 事实冲突被固化 | auth / token 风险被误判 | Stage 0 先完成 `SD-002` 迁移与 auth-session 事实校准 |
| Supabase Auth 邮件回流未覆盖 Zeabur 域名 | 忘记密码 / 改邮箱 / 注册确认邮件失败 | Stage 0 核查 Site URL / Redirect URLs，必要时按高风险流程确认 dashboard 修改 |
| Zeabur 单服务构建路径错误 | 部署成功率低或静态资源缺失 | Stage 0 先确认 Root Directory / Build / Start；Stage 1 保留 client build CI |

---

## 11. Codex 审查修订建议（交接 Claude Code）

> 来源：Codex 2026-05-22 对本 plan 的审查。以下建议已体现在本文修订中，Claude Code 接手时应重点复核。

1. 原方案同时写“不引入新依赖”和“加 `koa-static`”，存在冲突；建议允许 Stage 1 仅新增 `koa-static`，不要手写静态文件服务。
2. 原方案把 `koa-session` 写成 in-memory，与当前代码事实冲突；应统一改为“当前 `koa-session` 实现保持不变”，并先处理 `SD-002`。
3. 删 Vercel 后 Supabase Auth 邮件回流域名可能失效；Stage 0 必须核查 Site URL / Redirect URLs。
4. Stage 1 验收必须覆盖 SPA fallback、静态资源 MIME、`/api` 不被 fallback 吞掉、邮件回流 smoke test。
5. 部署精简期间不要删 client build CI；`vite build` 是核心路径，至少观察期内保留。
6. `spec-debt.md` 不能直接归档；先迁移 `SD-002` 到 auth-session audit 或 active risk register。

## 12. 维护说明

- 本 plan 派生独立 stage PR；每个 PR 合并后回填本 plan §8 执行记录表
- 全部 stage 完成后本 plan 归 `docs/archive/`
- 派生子 plan 创建后在 §8 对应 stage 补链接
