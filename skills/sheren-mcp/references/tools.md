# Sheren MCP 工具索引（67）

来源：Sheren `web/lib/mcp.ts` 的 `MCP_TOOL_DEFINITIONS`、`MCP_READ_ONLY_TOOLS`、`DESTRUCTIVE_TOOLS`（2026-12-21）。

标注：**只读** = `readOnlyHint`；**破坏性** = `destructiveHint`；空白 = 非只读写操作。工作区级工具都接受 `scope`（`personal`/`shared`）或 `workspace_id`，二选一。

## 工作区与协作（sheren-collab，13）

| 工具 | 作用 | 风险 |
|---|---|---|
| `list_workspaces` | 列出个人/共享工作区，返回 shared 是否可用 | 只读 |
| `create_workspace` | 新建工作区（带欢迎页） | |
| `create_workspace_invite` | 创建 7 天邀请链接（owner/admin，可选邮件） | |
| `accept_workspace_invite` | 接受邀请 token 加入工作区 | |
| `list_page_members` | 列出页面级成员权限（需编辑权限） | 只读 |
| `add_page_member` | 按邮箱设置工作区成员的页面角色 | |
| `update_page_member` | 修改页面成员角色 | |
| `remove_page_member` | 移除页面成员权限覆盖 | 破坏性 |
| `list_page_share_links` | 列出页面公开分享链接 | 只读 |
| `create_page_share_link` | 创建公开分享链接（view/edit、密码、有效期） | |
| `update_page_share_link` | 修改分享链接权限/标签/期限/密码 | |
| `revoke_page_share_link` | 撤销一条分享链接 | 破坏性 |
| `revoke_all_page_share_links` | 撤销页面全部分享链接（含旧链接） | 破坏性 |

## 页面、块、评论、搜索、文件、别名、侧栏（sheren-pages，24）

| 工具 | 作用 | 风险 |
|---|---|---|
| `list_pages` | 列出工作区页面（父页/标题过滤、分页） | 只读 |
| `read_page` | 读取页面元数据与纯文本正文 | 只读 |
| `create_page` | 创建页面（标题、可选父页） | |
| `update_page` | 改标题、图标、封面 URL（不改正文） | |
| `write_page_content` | 用 Markdown 替换或追加整页正文 | 破坏性 |
| `list_page_blocks` | 按文档顺序列出块（稳定 block_id，分页/深度/截断） | 只读 |
| `update_page_block` | 按 block_id 原地改单块文本或 props | |
| `delete_page` | 软删除页面 | 破坏性 |
| `search_workspace` | 搜索页面、数据库行、评论 | 只读 |
| `list_comments` | 列出页面评论 | 只读 |
| `create_comment` | 创建评论或回复（可锚定块、引用文本） | |
| `update_comment` | 改评论文本或解决状态 | |
| `delete_comment` | 删除评论及其回复 | 破坏性 |
| `list_files` | 列出工作区文件/附件（可按页面过滤） | 只读 |
| `upload_file` | 上传 base64 文件（≤8 MB，图片/PDF/Office/ZIP/文本） | |
| `download_file` | 下载文件，返回 base64 | 只读 |
| `delete_file` | 删除文件存储与数据库记录 | 破坏性 |
| `list_aliases` | 列出文本别名（替换规则） | 只读 |
| `set_alias` | 创建或更新文本别名 | |
| `delete_alias` | 删除文本别名 | 破坏性 |
| `list_favorites` | 列出当前用户的收藏 | 只读 |
| `set_favorite` | 添加/移除页面或数据库收藏 | |
| `list_sidebar` | 列出侧栏空间、收藏、最近项 | 只读 |
| `move_sidebar_item` | 移动/重排侧栏页面或数据库 | |

## 数据库（sheren-databases，14）

| 工具 | 作用 | 风险 |
|---|---|---|
| `list_databases` | 列出工作区数据库（可限定所属页面） | 只读 |
| `read_database` | 读取数据库元数据、列、行（分页） | 只读 |
| `create_database` | 创建数据库，可带列和初始行，可挂到页面 | |
| `delete_database` | 软删除数据库（创建者或 admin/owner） | 破坏性 |
| `append_database_rows` | 追加行（键为列名，一次最多 200 行） | |
| `update_database_row` | 按列名改行单元格 | |
| `delete_database_row` | 删除行 | 破坏性 |
| `add_database_column` | 添加列（select 选项、宽度、person 多选） | |
| `update_database_column` | 改名、宽度、select 选项、person 多选、formula 表达式 | |
| `delete_database_column` | 删除列（单元格留待后台清理） | 破坏性 |
| `list_database_views` | 列出视图 | 只读 |
| `add_database_view` | 添加视图（schema 枚举 table/board/chart/calendar/gallery） | |
| `update_database_view` | 改视图名称/类型/隐藏列/列顺序/分组/筛选/排序 | |
| `delete_database_view` | 删除视图（最后一个视图不可删） | 破坏性 |

## 自动化、旧账本与录音（sheren-automations，16）

| 工具 | 作用 | 风险 |
|---|---|---|
| `list_automations` | 列出当前用户在工作区创建的定时器 | 只读 |
| `create_automation` | 创建定时器（`daily_row` / `weekly_report`） | |
| `update_automation` | 改名称、小时/星期、启用状态 | |
| `delete_automation` | 删除定时器及运行记录 | 破坏性 |
| `list_entries` | 列出旧账本 entries，最新优先 | 只读 |
| `create_entry` | 从自然语言文本解析并创建 entries | |
| `update_entry` | 改标题、正文、置信度、todo 完成态 | |
| `delete_entry` | 软删除 entry | 破坏性 |
| `preview_entries` | 解析文本为预览 entries，不写入 | 只读 |
| `confirm_entries` | 确认预览 entries 并写入旧账本 | |
| `import_entries` | 批量导入旧账本（最多 500 条） | |
| `entries_to_database` | 把最多 10 条 entries 追加为数据库行 | |
| `review_entries` | 生成指定周的旧账本周报 Markdown | 只读 |
| `export_entries` | 导出全部旧账本为 Markdown | 只读 |
| `upload_capture` | 上传录音（≤10 MB，WebM/OGG/MP4/WAV，可带转写与时长） | |
| `get_capture` | 读取录音转写、元数据、签名音频 URL | 只读 |
