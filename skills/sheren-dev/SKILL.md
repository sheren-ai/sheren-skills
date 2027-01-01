---
name: sheren-dev
description: "舍人（Sheren）代码仓库开发与发布工作流：仓库布局与拉取推送、Web/Android 构建测试、文档先行、本地设计稿、CHANGELOG、线上部署与内存上限审计。用于在 sheren/backend/releases 仓库里改代码、跑测试、部署上线或排查发布。"
---

# Sheren 仓库开发与发布

> **2027-01-01 设计稿新规**：远端设计稿（`/design`、`/prototype`）与后台「设计稿」模块已全部下线，设计稿只在本地 `docs/design/index.html`（从 `data/hub/总入口.html`「舍人 · 设计稿总目录」进）。不要再新增线上设计稿路由、后台设计稿模块或云端设计稿页面。另有「舍人 · 当前设计」`docs/design/current/index.html` 专看当前状态：**按五个端——外部 Web / iOS / 安卓 / 小程序 / 后台——每端一个入口，入口是一排小卡（桌面 5 列一行，窄屏一行横滑，不滚长页）**，同端设计融合成完整可点的端侧体验（官网并入外部，Bifrost 与服务器监控并入后台）。小程序 `ends/miniprogram.html` 按 `study-buddy/miniapp` 实际页面 1:1 还原（列表 / 详情 / 编辑 / 登录 / 账号），右侧模拟数据面板可填假数据 / 跳过登录；窄屏底部抽屉。不放待确认、状态筛选、最新变化、维护说明或历史目录链接（这些由设计稿总目录负责）。维护改 `current-data.js` / `ends/*`，改完跑 `node docs/design/current/verify.mjs`（五端全流程）。详见 [references/design-drafts-local.md](references/design-drafts-local.md)。

维护者技能：需要舍人仓库访问权限；本机代理和服务器 SSH 信息见项目 `AGENTS.md`（`/root/workspace/sheren-ai/AGENTS.md`）。先读对应仓库的 `AGENTS.md`。

## 构建部署硬规矩（2026-12-27 用户要求）

- **禁止在 shawn 服务器上编译 / 构建**（Go、Web、APK 都不行）。
- **当前手机环境（本机）严禁构建 / 部署（2026-12-28 用户要求，硬性）**：只负责修改代码、提交并推送；不要在本机构建，不要触发 `deploy=true`，不要 SSH 到服务器部署。构建部署由用户在另一台机子操作。
- 除用户指定的构建机外，能用 GitHub Actions 的一律用 GitHub Actions 构建；不在本地或服务器手工编译后上传。
- **默认不直接部署（2026-12-28 用户要求，硬性）**：改完只提交推送，CI 照常跑，但不要自动 `deploy=true` 或直接跑部署脚本；每笔改动登记到 Sheren 共享区「部署台账与发布告知」<https://sheren.0xii.com/p/rb656mla>（台账 <https://sheren.0xii.com/p/8p657007>），明确区分「待部署 / 已部署 / 无需部署」。用户确认要部署时，先在页面「最新部署告知」写清本批项目与 commit、仍待部署清单、影响与回滚方式，确认后再执行，部署后回写状态与部署时间。
- 部署由用户在另一台机子操作；以下仅记录给部署机参考，当前手机本机不执行：后端 / `server-monitor`（仅在用户确认后）`gh workflow run backend-deploy.yml -R sheren-ai/backend --ref main -f deploy=true -f service=server-monitor`，再 `gh run watch <run-id> -R sheren-ai/backend --exit-status`。`gh` 在 `/usr/local/bin/gh`，用 `GH_TOKEN` 认证。
- APK：只走 GitHub Actions + GitHub Release，不再落 shawn 服务器。

## 仓库与目录

四个仓平级放在项目父目录（本机 `/root/workspace/sheren-ai/`）：

- `sheren/`：主仓。`web/`（Next.js 16 + Postgres）、`android/`（Kotlin/Compose，两个 flavor：`sheren` 与 `dshgo`）、`web/public/prototype/`（原型）、`docs/`。
- `backend/`：`sheren-agent`、`sheren-pay`、`server-monitor`、`study-buddy`、`agentos`、`bifrost`、`deploy/`。
- `releases/`：安装包发布页。**按需拉取**：只有用户明确要求发版/查看发布页时才克隆，平时不要在本机保留。
- `sheren-skills/`：Agent Skills。

`project-manage` 已废止。

## App 功能开关（dshgo，Android / iOS 两套 + 角色）

- DSH Go 的 iOS / Android 共用 `dshgo/app/lib` 的 Flutter UI / 状态层，平台原生壳分别在 `app/ios`（Swift）与 `app/android`（Kotlin）；不是两套界面代码。
- 后台「App 功能」是 v4（2027-01-01 起）：**角色 → 功能显影**，用户绑角色。`features[].online` = 默认角色「全部」（id `default`，未绑定 / 未登录用户用）；`roles[]` 每个角色带一套 `permissions:{android:{功能id:bool}, ios:{功能id:bool}}`；`assignments[]` = `{userId,email,roleId}`（一个用户一个角色）。分类、功能名称与介绍两平台共用。
- 接口：`GET /api/app/features?platform=android|ios`（也认 `X-App-Platform`；缺省 android 兼容旧版；返回最终显影 + roleId / roleName）；`GET|PUT /api/app/features/admin`（保存时保留 roles / assignments）；`PUT /api/app/features/roles`（`id=default` 写默认角色）、`DELETE /api/app/features/roles?id=`（被用户绑定 → 409）、`PUT /api/app/features/assignments`（`roleId` 空或 `default` = 恢复默认角色）。旧的 `permissions` 按用户 overrides 在 v3→v4 加载时迁移成「原用户授权」角色 + 绑定，可见性不变。
- 手机端 `dshgo/app/lib/state/app_features_state.dart` 按 `operatingSystemProvider` 选平台请求，缓存 key 带平台 + 会话哈希。改这块要同步 backend `sheren-agent/app_features.go`、admin `web-src/src/app-features-view.jsx`。本地原型 `docs/design/ui-prototype/prototypes/admin*.{js,css}` 只作本地参考（线上 `/prototype` 已下线，不再 1:1 强制）。
- 后台三个标签页：功能与分类 / 角色 / 用户角色。文档 `sheren/docs/product/app-features.md`。
- **Android 三档裁剪 / 门控范围（2027-01-01 盘点）**：现只有 13 个粗开关、`online[id] ?? true` 默认全开、隐藏 ≠ 停采集（`SherenPaymentListener` 常开）、超脑不在门控内；「全部功能」29 条只有 community / plugins 独立门控。改门控前先看 `references/android-feature-gates.md` 与 `sheren/docs/product/android-editions.md`（一套代码一个 APK + 角色 simple / lite / deep 的三档矩阵）。
- **2027-01-01 09:56 用户反馈（待重做）**：v4 的「功能显隐 → 角色 → 用户」还不是他要的；要按后台管理菜单思路：**菜单一级一级区分（Android / iOS 各一棵树）→ 角色挂菜单 → 用户挂角色**；角色示例超管 / 普通用户 / 企业管理人员 / 企业业务人员。先出本地设计稿 `sheren/docs/design/app-menu-roles/index.html`（设计稿 01：菜单配置 / 角色权限 / 用户角色三屏，入口 `docs/design/index.html`「App 功能权限」），确认后再改实装。
- **后台设计稿收口（2027-01-01 10:15，本地）**：`sheren/docs/design/admin/index.html` 是后台设计稿总览（后台管理框架原型 / App 功能权限 01 / 角色 02 / 服务器监控 3 版）；角色设计稿 02 = `docs/design/admin/roles.html`；服务器监控 3 版从 `backend/server-monitor/design/` 整包复制到 `docs/design/admin/server-monitor/`（原文件保留）。总目录 `docs/design/index.html` 的「后台设计稿」组已挂 5 张卡；不要上线。

## DSH Go 安卓：模型渠道 / 端侧模型 / HTML 预览

- 模型页支持自定义 OpenAI 兼容渠道（允许 `http://127.0.0.1:<port>/v1`）；舍人AI 渠道当前模型 `deepseek-v4.1-flash`，按量 ¥1 = 100 万 tokens（输入 + 输出）。
- APK 自带的 llama.cpp 是 Qwen2.5-1.5B / ctx 4096，只服务超脑总结，用完即停，不是 Agent 主模型。
- 项目 `.html` 可在 App 内预览并随文件变化自动重载；回复里的 `html` / `dsh-app` 代码块也可预览。
- 细节与出处见 [references/dshgo-cheap-model-html.md](references/dshgo-cheap-model-html.md)。

## 拉取与提交

```bash
export https_proxy=http://127.0.0.1:7890 http_proxy=http://127.0.0.1:7890
git -C <repo> -c http.version=HTTP/2 fetch --depth 1 origin
git -C <repo> merge --ff-only FETCH_HEAD
```

- 直连 GitHub 慢且会 TLS 中断；浅克隆务必走代理 + HTTP/2。
- 仓库自带 PowerShell 脚本（需 pwsh）：`backend/deploy/scripts/pull-all.ps1`、`commit-all.ps1 -Message "..."`。本机没有 pwsh 时用上面的 git 命令逐仓处理。
- 提交信息风格：`feat: ...`、`fix(scope): ...`、`release: ...`。
- GitHub 凭据由本机 credential helper 管理，**不要把 token 写进文件或文档**。

## Web 构建与测试（在 `sheren/web`）

```bash
./scripts/docker-dev.sh npm ci
./scripts/docker-dev.sh npm run typecheck
./scripts/docker-dev.sh npm test
./scripts/docker-dev.sh npm run build
```

- `docker-dev.sh` 用带内存上限的容器（默认 2GiB / 0 swap / 2 CPU，`NODE_OPTIONS=--max-old-space-size=1536`，容器名 `sheren-dev-web`）；不要在宿主机直接跑重构建。
- 冒烟：`web/scripts/smoke.sh`；E2E：`npm run test:e2e`。
- 本机（手机 Ubuntu 环境）没有 Docker 时用 GitHub Actions，不在 shawn 服务器编译；本机只做代码/文档修改和轻量检查。
- 注册：`POST /api/auth/register` 自 2026-12-31 起开放邮箱注册，不再要求 `SHEREN_SIGNUP_CODE` 邀请码（旧客户端 `invite` 字段忽略）；注册页没有邀请码输入框；`web/tests/open-registration.test.ts` 守住这个行为。

## 页面编辑器（BlockNote）

- 协作扩展：自定义扩展必须传给 `withCollaboration({ extensions: [...] })`，不能在展开后的顶层覆盖 `extensions`；否则页面只显示标题、正文空白。
- 列表样式：嵌套竖线来自 BlockNote React 的 `.bn-block-group .bn-block-group .bn-block-outer::before { border-left }`，覆盖时选择器要带 `.bn-editor`；列表项上下 padding 用 `3px 8px`。
- 块手柄菜单用 `SideMenuController` + `sideMenu={false}`；`blockTypeSelectItems` 的 Heading 与 Toggle Heading 要按 `props.isToggleable` 区分文案。
- 选中菜单用 `FormattingToolbarController` 自定义；复用 `getFormattingToolbarItems` 按 key 取默认按钮，文件下载继续走 URL 白名单。
- 详细踩坑与本地 Playwright 验证见 [references/editor-ui-2026-12-29.md](references/editor-ui-2026-12-29.md)。

## 后端管理后台前端（`/console`）

- 源码在 `backend/sheren-agent/web-src`（React + Vite，`src/styles.css`）；嵌入的服务器监控 / 支付页分别在 `backend/server-monitor/web-src`、`backend/sheren-pay/web-src`。
- 手机端样式：`styles.css` 的 `@media (max-width: 960/640/400px)` 断点；控制台 iframe 的注入样式在 `src/admin-shell.jsx`，注意不要把内嵌页的移动端内边距用 `!important` 覆盖掉。
- 改实现要同步 `sheren/web/public/prototype/admin.css`（原型 1:1），并更新 `sheren/docs/CHANGELOGS.md`、`docs/product/super-admin.md`、`backend/README.md`。
- 当前手机本机只做代码 / 文档修改和轻量静态检查（如 `git diff --check`），不跑 `npm ci` / `npm run build`、不构建；构建与部署均由用户在另一台机子操作。

## Android 构建（在 `sheren/`）

```bash
docker build -t sheren/android-builder docker/android
docker run --rm --memory=3g --memory-swap=3g -v "$PWD/android:/work" -w /work sheren/android-builder ./gradlew :core:test
docker run --rm --memory=3g --memory-swap=3g -v "$PWD/android:/work" -w /work sheren/android-builder ./gradlew :app:assembleDebug
```

- 两个 flavor 共用 `src/main` 和 `core`；通用功能默认同一批改动，不要只落一个 flavor。
- 自托管更新走 `https://sheren.0xii.com/download/android/latest.json`，不接 GitHub Releases。

## 文档与原型（2027-01-01 起：设计稿只留本地，不再 1:1）

- **先文档后代码**：功能/重构先更新 `docs/product/*`、`docs/adr/*` 或设计文档，再改代码。
- **设计稿只留本地（2027-01-01 新规，覆盖原型 1:1 规则）**：线上 `/design`、`/prototype` 与后台「设计稿」模块已下线，`web/app/design`、`web/app/prototype` 已删；`web/public/prototype/` 只保留生产 `/products` 所需资产（products-blocks* / sokoban-levels.js / xiaosheren-idle.png）。设计稿全部在本地 `docs/design/index.html` → `data/hub/总入口.html`「舍人 · 设计稿总目录」；原型与开发 1:1 强制要求不再适用。
- 原 `/prototype`、`/design` 的设计稿已搬到 `docs/design/ui-prototype/prototypes/`（file:// 打开；内部链接为相对路径），云端旧快照在 `docs/design/ui-prototype/cloud-archive/`。
- 改完更新 `docs/CHANGELOGS.md`；发布记录在 `docs/release/`。
- 设计系统：Notion 风格中性令牌，边框优先，圆角 8/12，主按钮黑底白字。
- **生产 `/products` = 08 积木 BLOCKS + 3D 便签产品文档**（2027-01-01，web-v2027.01.01-1 / sheren f718a4d）：hero 下一行 5 张等大 `.v8-note` 3D 便签（无文字描述，文档区 217px；≤980 横滑），`?p=` 是 `.dn-*` 3D 便签文档（`dn-nav` 侧栏 / `dn-article`）；原文档式导航文案版（web-v2026.12.31-8 / sheren ddbefea）已被替换：`products-blocks.{html,css,js}` + `products-blocks-data.js` + `products-blocks-contact.html`；首页左侧小舍人推箱子（三档难度，3D 棋盘，移动端方向键，过关自动下一关）+ 右侧五块散落 3D 积木；**网页版积木直接 → `/home`**，其余四个 → `/products?p=…` 文档式详情页（左侧 sticky 文档导航 + 右侧文章）；hero 下 `.v8-docs` 产品文档导航（先介绍网页版）+ 页头「产品文档 ↓」→ `#docs`；footer 下滑才展示、无微信号，联系方式只在 `/products/contact`。路由 `web/app/products/route.ts` → products-blocks.html + `web/app/products/contact/route.ts`。改完跑 `screenshot-products-blocks.mjs` + `screenshot-suite.mjs`。
- **E · 棱镜 3D 已回滚（先不上线）**：2026-12-31 早上做过 E 版（白底留白 + 五面 3D 棱镜；数据 v0.4.0 只有 web live，其余 beta + contactWechat=jacktianxz007 + betaRemark），10:11 用户说「先不要上线，先设计 10 版，本地展示设计稿就好」→ `git revert e9a639e` + `git revert 09312bb`（web-v2026.12.31-4 / backend-v2026.12.31-2），线上回到 D 版 + 旧数据（4 已上线 / 1 内测）。**别再按 E 版部署**。
- **本地 10 版设计稿**：`docs/design/ui-prototype/products-10/`（index.html + lab.css + lab.js，纯静态 0 外部依赖）——第 3 轮（1 / 4 / 5 / 8 / 9 保留，其余 5 版重做）：01 浮岛 / 02 折扇 / 03 气泡 / 04 多米诺 / 05 叠影 / 06 风车 / 07 翻牌 / 08 积木 / 09 挂签 / 10 涟漪；`python -m http.server 8791 --bind 127.0.0.1 --directory docs/design/ui-prototype/products-10` 看。**08 积木已落成生产 `/products`**；其余 9 版仅本地。**产品文档 · 3D 便签本地设计稿 v2**：`products-10/products-docs.html`（整页搬生产 /products 积木稿 + hero 下一行 5 张等大 3D 便签文档区 docsBand + `#/<id>` 3D 便签详情，数据 products-blocks-data.js；总目录 gallery 与个人 `data/hub/总入口.html` 舍人组「舍人 · 设计稿总目录」有入口，file:// 直接打开，不再起 8791 服务），未上线。旧 `docs-notes.html` 是历史稿。
- **推箱子小游戏**：本地详细页 `docs/design/ui-prototype/prototypes/sokoban.html`、极简页 `sokoban-minimal.html`（99 关；默认小棋盘，顶栏「放大」切换 `body.is-large`，共用 localStorage `sheren.design.sokoban.v1`）。生产 `/products` 里的推箱子仍由生产 `products-blocks.*` 负责。
- TXZ 本机 `vite build` 报 `[vite:esbuild-transpile] remove C:\Users\...\Temp\esbuild-... Access is denied`：把 `TEMP/TMP/TMPDIR` 指到仓库内目录再跑（watcher `_npm_env()` 已改为 `state/worktrees/npm-temp`，backend `45fb23a`）。

## 线上部署（shawn 服务器）

- 先 `ssh shawn`（详见 `sheren-ops` skill）。
- 线上布局：`/home/jack/code/{sheren-agent,agentos,bifrost,study-buddy}`；Sheren Web 生产运行目录 `/data/sheren/current`，协作服务代码 `/home/shawn/code/sheren/web`；详见 `backend/README.md`「服务端布局」。
- systemd 单元：`sheren.service`、`sheren-collab.service`、`sheren-staging.service`、`sheren-automation.timer`、`sheren-agent.service`、`sheren-pay.service`、`sheren-monitor.service`、`study-buddy.service`、`study-buddy-api.service`、`sheren-kms.service`。
- 部署前备份；改 systemd/compose 后 `sudo systemctl daemon-reload`，重启对应服务并看 `journalctl -u <unit> -n 50`。
- **内存上限**：所有舍人服务/Docker 都有硬上限且禁 swap；改动后 `sudo deploy/scripts/memory-audit.sh` 必须 `MEMORY AUDIT: PASS`；apply 用 `sudo deploy/scripts/apply-memory-limits.sh`。验证看 cgroup（`memory.max`、`memory.swap.max`），不能只看 `docker inspect`。

## 发布（releases）

- 看 `releases/README.md`、`releases/AGENTS.md`；Web/Android 版本与发布记录同步 `sheren/docs/release/`。
- iOS 安装包（`sheren-dshgo-<version>.ipa`）在 Windows 上的侧载见 `skills/sheren-ios/SKILL.md`：用 iloader 2.4.8，不要用 AltServer 1.8.7（`-20970`）。

## 收尾清单

- [ ] 对应仓库 AGENTS.md 规则（文档 / 原型 / CHANGELOG / 内存）
- [ ] 测试或至少 typecheck / 相关单测
- [ ] 线上验证（服务状态、日志、冒烟）
- [ ] commit + push（凭据不落盘）
- [ ] 更新 `sheren-skills`（新增/更新技能）
- [ ] 写 `records/YYYY-MM-DD.md` 留痕
