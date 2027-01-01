# 设计稿只留本地（2027-01-01 用户定）

- 远端设计稿全部下线：`/design`、`/prototype`、后台「系统 → 设计稿」模块；不要重新加回来。
- 唯一入口：`data/hub/总入口.html` →「舍人 · 设计稿总目录」→ `external/sheren/docs/design/index.html`（file://）。
- 原 `/design`、`/prototype` 文件在 `external/sheren/docs/design/ui-prototype/prototypes/`（内部链接已改相对路径；生产链接改 https://sheren.0xii.com）。
- `web/public/prototype/` 只剩生产 `/products` 资产：products-blocks*、products-blocks-contact.html、sokoban-levels.js、xiaosheren-idle.png。`data.js` 等设计稿资源已搬走，别再按旧路径读。
- `web/app/design/**`、`web/app/prototype/**` 已删；后台 `admin-shell.jsx` 的 DesignModule / DESIGN_DRAFTS / isFrame design 已删；不要恢复。
- 云端旧镜像页（Sheren 项目管理 → Sheren 三端样式原型）已归档 ZIP 到 `docs/design/ui-prototype/cloud-archive/` 后删除。
- 设计稿是本地存档，不再与开发强制 1:1；新需求按实际产品实现走。工具 `screenshot-*-design / sokoban` 等旧脚本以历史文件保留。
- 2027-01-01 晚重做 **三端大入口**：`external/sheren/docs/design/three-end/`（index.html + three-end.css + three-end.js）。三个大卡 外部 / iOS / 安卓；hash 路由 `#/external` / `#/ios` / `#/android`，外部全屏 Web 工作台，iOS / 安卓是手机壳；设计稿内不放返回按钮，浏览器返回靠 hashchange 回入口；全部模拟数据。本地总目录三端入口链新页，旧 `ui-prototype/prototypes/index.html` 归「存档」。
