# 设计稿只留本地（2027-01-01 用户定）

- 远端设计稿全部下线：`/design`、`/prototype`、后台「系统 → 设计稿」模块；不要重新加回来。
- 唯一入口：`data/hub/总入口.html` →「舍人 · 设计稿总目录」→ `external/sheren/docs/design/index.html`（file://）。
- 原 `/design`、`/prototype` 文件在 `external/sheren/docs/design/ui-prototype/prototypes/`（内部链接已改相对路径；生产链接改 https://sheren.0xii.com）。
- `web/public/prototype/` 只剩生产 `/products` 资产：products-blocks*、products-blocks-contact.html、sokoban-levels.js、xiaosheren-idle.png。`data.js` 等设计稿资源已搬走，别再按旧路径读。
- `web/app/design/**`、`web/app/prototype/**` 已删；后台 `admin-shell.jsx` 的 DesignModule / DESIGN_DRAFTS / isFrame design 已删；不要恢复。
- 云端旧镜像页（Sheren 项目管理 → Sheren 三端样式原型）已归档 ZIP 到 `docs/design/ui-prototype/cloud-archive/` 后删除。
- 设计稿是本地存档，不再与开发强制 1:1；新需求按实际产品实现走。工具 `screenshot-*-design / sokoban` 等旧脚本以历史文件保留。
- 2027-01-01 晚重做 **三端大入口**：`external/sheren/docs/design/three-end/`（index.html + three-end.css + three-end.js）。三个大卡 外部 / iOS / 安卓；hash 路由 `#/external` / `#/ios` / `#/android`，外部全屏 Web 工作台，iOS / 安卓是手机壳；设计稿内不放返回按钮，浏览器返回靠 hashchange 回入口；全部模拟数据。本地总目录三端入口链新页，旧 `ui-prototype/prototypes/index.html` 归「存档」。
- **当前设计按四个端（2027-01-01 11:06 用户确认）**：`docs/design/current/index.html`（「舍人 · 当前设计」），个人 `data/hub/总入口.html` 的「舍人」组第一位（`sheren-design-current`，`PORTAL_TILES` + menu 在 `tools/life/build_portal.py`）；设计稿总目录 `docs/design/index.html` 的顶栏 / hero 入口卡也链到这里。**它只展示四个端，每端一个入口，同端设计融合成一套完整可点的端侧体验**（不是按单品拆卡，也不是历史目录 / 维护 dashboard）：每张卡只有截图 + 端名 + 一句说明 +「进入体验」；不放待确认、状态 / 筛选、最新变化、维护说明或历史目录链接（这些由设计稿总目录负责）。`current-data.js` 结构只有 `updatedAt` + `items`（字段 `id / kicker / title / summary / date / href / shot / alt`），四项 = **外部 Web / iOS / 安卓 / 后台**。
  - 外部：`docs/design/current/ends/external.html`，顶栏切「产品官网（产品入口 + 3D 便签文档）」/「舍人网页版（完整 Web 原型，`web.html?embed=1` 隐藏原型外壳条）」。
  - iOS / 安卓：`docs/design/current/ends/ios.html` / `android.html`，各自设备壳，共用 `mobile-end.css` / `mobile-app.js` / `mobile-icons.js`；端内可走：今天 → 记录（8 条、类型筛选、详情）→ 统计（今天 / 本周 / 本月）→ 我的 → 数据接入（5 个源 → 详情 → 欧路连接 / 自动记录计数 / 自动同步 / 移除）；首页 → AI 对话（发送前预算 → 发送后实际 / TPS）→ 用量与配额 → 返回。
  - 后台：`docs/design/ui-prototype/prototypes/admin.html` 完整后台壳；总览 / 用户 / 订单 / 额度 / App 功能 / 支付 / 服务器监控 / Bifrost 模型网关都在那里（`#/bifrost/overview`、`#/server/traffic` 可深链），不再单独放服务器监控或 Bifrost 卡。
  - App 样式 C 清透、数据接入 A 清单、Token 用量 B 仪表都融进 iOS / 安卓端体验；服务器监控 A、Bifrost 融进后台；产品官网 / 文档融进外部。改对应 `ends/*` 或 `current-data.js` 后，在 `external/sheren` 根目录跑 `node docs/design/current/verify.mjs`：重拍四张 1280×800 端卡 + 整页截图，并校验四端完整流程、4 卡、1440 / 390、设计稿总目录 / 个人总入口、0 console error。历史时间 `docs/CHANGELOGS.md`，维护说明 `docs/design/current/README.md`。
- **别把待确认稿放当前页**：App 功能权限 01（菜单 → 角色 → 用户）、角色 02（角色库与成员）仍是待确认稿，只在设计稿总目录；当前四端里的 iOS / 安卓是已采用方向（C 清透 + 数据接入 A + Token 用量 B），后台里的服务器监控是 A 暖纸侧栏（三版仅留存档）。
