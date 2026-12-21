# Sheren 页面工具参数参考

来源：`web/lib/mcp.ts`（2026-12-21）。所有工作区级工具都接受 `scope`（`personal` 默认 / `shared`）或 `workspace_id`，二选一；下表不重复列出。

## 页面

### `list_pages`（只读）

- 可选：`parent_id`（父页 id）、`query`（标题子串，不区分大小写）、`limit`（默认 100，上限 300）、`offset`（默认 0）。
- 返回：`workspace`、`pages`、`count`、`total`、`offset`、`truncated`。

### `read_page`（只读）

- 必填：`page_id`。
- 返回页面元数据与纯文本正文；不含块 id 与块结构。

### `create_page`

- 必填：`title`。
- 可选：`parent_id`（父页 id）。
- 新页正文为空；用 `write_page_content` 写正文。

### `update_page`

- 必填：`page_id`。
- 可选：`title`、`icon`（emoji 或文本）、`cover_url`。
- 只改元数据，不改正文。

### `write_page_content`（破坏性）

- 必填：`page_id`、`markdown`。
- 可选：`mode` = `replace`（默认）或 `append`。
- `replace` 清空整页正文，包括 `database`、`pageLink`、`webEmbed`、`file`、`callout` 等自定义块；`append` 保留现有块并追加普通块。
- Markdown 通过 BlockNote 转块后写入协作文档；写入后刷新搜索索引。需要保留自定义块时改用 `update_page_block`。

### `list_page_blocks`（只读）

- 必填：`page_id`。
- 可选：`limit`（默认 100，上限 500）、`offset`（默认 0）、`max_depth`（根块 0，默认 20，上限 50）。
- 返回 `page`、`blocks`（文档先序，扁平父关系）、`count`、`total`、`offset`、`limit`、`max_depth`、`has_more`、`depth_truncated`、`truncated`。
- 每块字段：`id`、`type`、`props`、`content`、`text`、`parent_id`、`depth`、`has_children`、`text_truncated`、`content_truncated`。单块 `text` 截断到 2000 字符，`content` 约 4000 字符预算。
- 超过 `max_depth` 的块仍计入 `total` 但不返回，`depth_truncated=true`。

### `update_page_block`

- 必填：`page_id`、`block_id`。
- 可选：`text`（≤100000 字符，可为空字符串）、`props` 对象；至少一个。
- `text`：仅 inline/plain 块；把内联内容替换为纯文本，去掉原有格式与链接；对 `content: "none"` 或 `table` 块报错。
- `props`：按块类型 schema 严格校验；未知/不适用/不可变属性报错；字符串属性 ≤10000 字符；`id`、`type` 不可改。
- 无实际变化时返回 `changed: false`，不写协作文档。
- 保留块 id、类型、子块、其它块和自定义块；写入后刷新 `updated_at` 与搜索索引。没有 `insert_page_block` / `delete_page_block`。

### `delete_page`（破坏性）

- 必填：`page_id`。软删除，页面移出工作区。需要创建者或管理员权限。

## 搜索

### `search_workspace`（只读）

- 必填：`query`（搜索文本）。
- 可选：`limit`（默认 20，上限 100）。
- 覆盖页面、数据库行、评论文本；不支持创建者/日期/类型筛选。

## 评论

### `list_comments`（只读）

- 必填：`page_id`。

### `create_comment`

- 必填：`page_id`、`body`（1-2000 字符）。
- 可选：`parent_id`（回复父评论 id）、`block_id`（锚定块 id）、`quote`（引用文本，≤200 字符）。

### `update_comment`

- 必填：`page_id`、`comment_id`。
- 可选：`body`（新文本）、`resolved`（boolean，解决/重开）。

### `delete_comment`（破坏性）

- 必填：`page_id`、`comment_id`。同时删除回复。

## 文件

### `list_files`（只读）

- 可选：`page_id`（按页面过滤）。
- 最多返回 500 条。

### `upload_file`

- 必填：`mime`、`content_base64`（base64 字节）。
- 可选：`page_id`（挂到页面）、`filename`（原始文件名含扩展名）。
- 支持图片与 PDF/Office/ZIP/文本等附件，最大 8 MB；MIME 与扩展名都会校验。

### `download_file`（只读）

- 必填：`file_id`。返回 base64 内容。

### `delete_file`（破坏性）

- 必填：`file_id`。删除存储和数据库记录。

## 文本别名（用户级，无工作区参数）

- `list_aliases`（只读）：列出当前用户的替换规则。
- `set_alias`：必填 `from`（别名文本）、`to`（替换文本）；新建或更新。
- `delete_alias`（破坏性）：必填 `from`。

## 收藏与侧栏

### `list_favorites`（只读）

- 无必填参数；按当前工作区过滤。

### `set_favorite`

- 必填：`target_type`（`page` / `database`）、`target_id`、`favorite`（boolean）。

### `list_sidebar`（只读）

- 可选：`recent_limit`（默认 5，上限 30）。传 `scope`/`workspace_id` 时只返回该工作区；不传返回全部侧栏空间/收藏/最近项。

### `move_sidebar_item`

- 必填：`item_type`（`page` / `database`）、`item_id`。
- 可选：`parent_id`（新父页 id，`null` 表示顶层）、`before`（`{type,id}` 放在其前）、`after`（`{type,id}` 放在其后）。
