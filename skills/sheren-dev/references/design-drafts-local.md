# 设计稿只留本地（2027-01-01 用户定）

- 远端设计稿全部下线：`/design`、`/prototype`、后台「系统 → 设计稿」模块；不要重新加回来。
- 唯一入口：`data/hub/总入口.html` →「舍人 · 设计稿总目录」→ `external/sheren/docs/design/index.html`（file://）。
- 原 `/design`、`/prototype` 文件在 `external/sheren/docs/design/ui-prototype/prototypes/`（内部链接已改相对路径；生产链接改 https://sheren.0xii.com）。
- `web/public/prototype/` 只剩生产 `/products` 资产：products-blocks*、products-blocks-contact.html、sokoban-levels.js、xiaosheren-idle.png。`data.js` 等设计稿资源已搬走，别再按旧路径读。
- `web/app/design/**`、`web/app/prototype/**` 已删；后台 `admin-shell.jsx` 的 DesignModule / DESIGN_DRAFTS / isFrame design 已删；不要恢复。
- 云端旧镜像页（Sheren 项目管理 → Sheren 三端样式原型）已归档 ZIP 到 `docs/design/ui-prototype/cloud-archive/` 后删除。
- 设计稿是本地存档，不再与开发强制 1:1；新需求按实际产品实现走。工具 `screenshot-*-design / sokoban` 等旧脚本以历史文件保留。
- 2027-01-01 晚重做 **三端大入口**：`external/sheren/docs/design/three-end/`（index.html + three-end.css + three-end.js）。三个大卡 外部 / iOS / 安卓；hash 路由 `#/external` / `#/ios` / `#/android`，外部全屏 Web 工作台，iOS / 安卓是手机壳；设计稿内不放返回按钮，浏览器返回靠 hashchange 回入口；全部模拟数据。本地总目录三端入口链新页，旧 `ui-prototype/prototypes/index.html` 归「存档」。
- **当前设计只展示当前（2027-01-01；10:56 用户更正）**：`docs/design/current/index.html`（「舍人 · 当前设计」），个人 `data/hub/总入口.html` 的「舍人」组第一位（`sheren-design-current`，`PORTAL_TILES` + menu 在 `tools/life/build_portal.py`）；设计稿总目录 `docs/design/index.html` 的顶栏 / hero 入口卡也链到这里。**它只展示当前这一稿，不是历史目录，也不是维护 dashboard**：每张卡只有截图 + 标题 + 一句说明 +「进入模拟」；不放待确认稿、状态 / 筛选、最新变化、维护说明或历史目录链接——这些继续由另一个菜单「设计稿总目录」负责。`current-data.js` 是唯一维护点，结构只有 `updatedAt` + `items`（字段 `id / kicker / title / summary / date / href / shot / alt`）；旧稿 / 待确认稿留在 `docs/design/index.html`，不要放当前页。当前 8 条：产品入口 08 积木 + 3D 便签、产品文档 3D 便签、三端入口 + Bifrost、后台管理框架、服务器监控 A 暖纸侧栏、App C 清透、数据接入 A 清单、Token 用量 B 仪表。改完 `current-data.js` 后，在 `external/sheren` 根目录跑 `node docs/design/current/verify.mjs`：按每个 href 重拍 1280×800 卡片预览到 `shots/`，并校验 8 卡、每条只有两个同 href 链接、无历史目录 / 状态 / 筛选等杂项、图片加载、1440 / 390 无溢出、设计稿总目录入口、个人总入口 file:// iframe、0 console error。历史时间 `docs/CHANGELOGS.md`，维护说明 `docs/design/current/README.md`。
- **别把待确认稿放当前页**：App 功能权限 01（菜单 → 角色 → 用户）、角色 02（角色库与成员）仍是待确认稿，只在设计稿总目录；服务器监控 2026-12-23 已选 A 暖纸侧栏并上线（三版仅作对照，当前页只链 A）；App 样式选 C 清透、数据接入选 A 清单、Token 用量选 B 仪表。
