# Sheren 能力盘点与 Skill 封装范围

状态：2026-12-21

依据：sheren 仓库 `README.md`、`AGENTS.md`、`docs/product/*.md`、`web/lib/mcp.ts`、`web/app/mcp/route.ts`。

## 结论

Sheren 是 Notion 形状的 AI 工作台：页面、数据库、视图、评论、文件、定时器是基础能力，AI 是统一入口。当前最适合对外封装为 Agent Skill 的能力面是内置 MCP `/mcp`：67 个工具，覆盖页面与块、数据库、协作、自动化和旧账本/录音，鉴权用独立 MCP Key（`shm_`）。

浏览器 Cookie 专属能力（AI Agent 对话、计费、管理后台、Webhook 配置、历史版本等）目前没有 Key 鉴权入口，或被官方 MCP 刻意排除，暂不封装。全部候选见下方清单。

本仓库已把 67 个工具按资源域拆成 4 个执行 skill 和 1 个接入/路由 skill：

| Skill | 负责能力 | 工具数 |
|---|---|---|
| `sheren-mcp` | 端点、鉴权、配置、工作区选择、写前确认、协议与错误、67 工具索引 | 索引 |
| `sheren-pages` | 页面、块、评论、搜索、文件、别名、收藏、侧栏 | 24 |
| `sheren-databases` | 数据库、列、行、视图、筛选排序 | 14 |
| `sheren-collab` | 工作区、邀请、页面成员、公开分享链接 | 13 |
| `sheren-automations` | 定时器、旧账本 entries、录音 capture | 16 |

## 能力全景

| 领域 | 当前能力 | Skill 覆盖 | 说明 |
|---|---|---|---|
| 页面与正文 | BlockNote 编辑器、Yjs 实时协作、自定义块（database/pageLink/webEmbed/file/callout）、图标/封面、模板、页面锁、历史版本、回收站、导入导出、评论、搜索 | `sheren-pages` 覆盖页面元数据、正文、块级编辑、评论、搜索、文件、别名、收藏/侧栏 | 历史版本、回收站、模板、页面锁、私有可见性、导入导出、反向链接未走 MCP |
| 数据库 | 15 种列类型（含 formula/relation/rollup）、8 种视图（table/board/list/timeline/calendar/chart/gallery/form）、筛选排序分组、批量操作、行详情页、数据库角色 | `sheren-databases` 覆盖建库、列、行、5 种视图、筛选排序分组 | MCP 不建 relation/rollup 列配置，不暴露 list/timeline/form 视图及图表/日历/看板详细配置，不暴露数据库角色/字段隐藏管理 |
| 工作区与协作 | 多工作区、侧栏、收藏、邀请、工作区角色、页面成员角色、多分享链接、通知收件箱、审计日志、Webhook | `sheren-collab` 覆盖工作区、邀请、页面成员、分享链接 | 工作区成员管理、通知、审计日志、Webhook 配置未走 MCP |
| 自动化与采集 | `daily_row` / `weekly_report` 定时器、运行记录、旧账本 entries、Web/Android 录音、capture 上传 | `sheren-automations` 覆盖定时器、entries、capture | 定时器运行记录/手动执行、Web 录音 UI、Android 端侧语音不在 MCP |
| AI 工作台 / Agent | `/home` Agent 对话、页面上下文、计划确认执行、审计、自定义 Agent/记忆/触发器 | 未封装 | MCP 明确不暴露 Agent 对话/执行接口，避免递归调用和 prompt 注入扩大面 |
| MCP | `/mcp` 无状态 Streamable HTTP（2026-07-28 与 2025-era 客户端）、67 工具、Key 管理、启用开关、个人/共享工作区、600 次/分钟限流 | `sheren-mcp` 覆盖接入与使用约定 | Key 创建/吊销/启用开关只能登录 `/account` 操作，MCP 不管理 Key |
| 账号、会员与额度 | 邮箱/微信登录、邀请码、控制台 SSO、MCP 开关、会员套餐、token 额度、Jeepay 支付 | 未封装 | 权限敏感且接口只认 Cookie，不适合公开 skill |
| 客户端与其他 | Android 原生壳（Compose + 正文 WebView）、离线快照/搜索、自托管更新、PWA 静态缓存、公开分享页 SEO、学习统计外部站点 | 未封装 | 客户端能力不是 MCP 能调用的服务端能力；后续如需可做内部开发/发布 skill |

## MCP 未暴露的产品能力

这些能力已经在 Sheren 中存在，但 67 个 MCP 工具覆盖不到。若要做成公共 skill，需要先增加 MCP 工具或明确使用 Cookie 会话。

- **页面**：历史版本与恢复、回收站、模板、复制、页面锁、私有页面可见性/页面成员之外的权限设置、Markdown/HTML/CSV/ZIP 导入导出、反向链接/活动流、评论表情反应、建议模式、评论 SSE。
- **数据库**：relation/rollup 列配置（MCP 只能读写已有列的值，建列工具不带 relation/rollup 配置参数）、list/timeline/form 视图创建（MCP schema 枚举 5 种视图）、图表/日历/看板/时间线详细配置、行详情页、数据库角色与字段隐藏管理、批量多选/TSV 粘贴、工作区成员目录查询（person 列需要 user id）。
- **协作与账号**：工作区成员管理/角色修改、通知收件箱与偏好、审计日志、出站 Webhook、自定义 Agent/记忆/触发器、登录注册/微信/SSO、MCP Key 管理与启用开关、会员/额度/支付、管理后台。
- **自动化与采集**：定时器运行记录与手动执行/重试、Web 录音 UI、Android 端侧 ASR/离线队列。
- **搜索**：MCP `search_workspace` 只有 `query` 和 `limit`；创建者/日期/类型筛选、相关度排序等只在 Web 端。

## 刻意不封装的面

- **账号与 MCP Key 管理**：只接受登录 Cookie，MCP Key 不能管理 Key。
- **计费与配额**：权限敏感，且为产品内部/管理接口。
- **Agent 对话与执行**：MCP 官方排除，避免递归调用和 prompt 注入扩大面。
- **内部协作服务**：`/internal/*` 与 127.0.0.1:3105 是内网接口，不得对外暴露。
- **Android 客户端内部实现**：属于仓库开发工作，不是 Sheren 数据能力。

## 后续候选 Skill

1. **`sheren-dev`**（已实现，2026-12-27）：Sheren 仓库开发/部署工作流（Docker 容器内 typecheck/test/build、文档先行、CHANGELOG、systemd 内存上限、备份与发布）。面向维护者，需要仓库访问权限。配套维护者技能 **`sheren-ops`**（shawn 服务器运维）与 **`sheren-local-stats`**（舍人AI 本地统计页）。
2. **`sheren-recipes`**：纯组合现有 67 个工具的任务配方，例如项目看板、每周复盘数据库、读书笔记库、内容日历，不需要新增后端。
3. **`sheren-webhooks` / `sheren-audit`**：工作区 Webhook 与审计日志。需要先给 `/api/*` 或 MCP 增加 Key 鉴权入口。
4. **`sheren-agent-ops`**：自定义 Agent、记忆、触发器管理。需要新增 MCP 工具或 Cookie 会话。
5. **`sheren-repo-sync`**：Markdown/CSV 批量导入导出、页面模板。需要新增 MCP 工具（例如批量导入）。

## 维护

- 工具定义真源：`web/lib/mcp.ts` 的 `MCP_TOOL_DEFINITIONS`、`MCP_READ_ONLY_TOOLS`、`DESTRUCTIVE_TOOLS`。
- 产品能力真源：`docs/product/*.md`、`AGENTS.md`。
- 更新 MCP 工具后同步修改 `skills/*/references/*.md` 与本文，并用 MCP `tools/list` 验证。
- 文档中标注的待完成/待发布项可能变化：`content-blocks.md`（callout）、`knowledge-links.md`、多份 `android-*.md` 有“待合并/部署/发布”标记；`AGENTS.md` 仍写“图表视图未完成”，但 `database-views.md` 已描述实现，二者口径不一致，以代码和实测为准。
