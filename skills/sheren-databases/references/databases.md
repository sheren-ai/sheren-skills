# Sheren 数据库工具参数参考

来源：`web/lib/mcp.ts` 与 `web/lib/database.ts`（2026-12-21）。所有工作区级工具都接受 `scope`（`personal` 默认 / `shared`）或 `workspace_id`，二选一；下表不重复列出。

## 只读

### `list_databases`（只读）

- 可选：`page_id`（只返回挂在该页面的数据库）。
- 返回工作区数据库列表。

### `read_database`（只读）

- 必填：`database_id`。
- 可选：`limit`（默认 200，上限 500）、`offset`（默认 0）。
- 返回 `database`（id/shortId/workspaceId/pageId/title/pageTitle）、`columns`（含 `id`、`name`、`type`、`options`、`width`、`formula`、`relation`、`rollup`、`person`）、`rows`（`id`、`title`、`cells`、`createdAt`、`updatedAt`）、`views`、`total`、`offset`、`truncated`。
- 单元格 key 是列 id（取用列名写入时需对照 `columns[].name`）。

### `list_database_views`（只读）

- 必填：`database_id`。返回视图定义数组（含筛选、排序、分组、隐藏列、图表/日历配置等）。

## 数据库

### `create_database`

- 必填：`title`。
- 可选：`page_id`（挂到的页面，需页面编辑权限）、`columns`、`rows`。
- `columns`: `[{ name, type, options?, allow_multiple? }]`，最多 20 列；不给列时创建默认“名称”文本列。
  - `type` 同支持类型；`options` 为字符串数组或 `[{name, color?}]`（select/multi_select）；`allow_multiple` 用于 person 列。
  - relation/rollup 列无法通过 MCP 创建（缺配置参数，会报错）。
- `rows`: 以列名为 key 的对象数组，最多 200 行。
- 需要非 viewer 角色。

### `delete_database`（破坏性）

- 必填：`database_id`。软删除；仅创建者或工作区 admin/owner。

## 行

### `append_database_rows`

- 必填：`database_id`、`rows`（非空数组，最多 200；每个元素是 `{列名: 值}`）。
- 校验所有列存在、非计算列、非隐藏、relation 反向库可编辑；写入后自动收敛 reciprocal relation；触发 `database.row.created` webhook。
- 返回 `{ ok: true, rowIds }`。

### `update_database_row`

- 必填：`database_id`、`row_id`、`cells`（`{列名: 新值}`）。
- 校验同上；更新 reciprocal relation；触发 `database.row.updated` webhook。
- 返回 `{ ok, rowId, relationUpdates }`。

### `delete_database_row`（破坏性）

- 必填：`database_id`、`row_id`。触发 `database.row.deleted` webhook。

## 列

### `add_database_column`

- 必填：`database_id`、`name`、`type`。
- 可选：`options`（select 选项，字符串数组或 `[{name, color?}]`）、`width`（80-640）、`allow_multiple`（person 多选）。
- relation/rollup 无法通过 MCP 配置。
- 返回 `{ column }`。

### `update_database_column`

- 必填：`database_id`、`column_id`。
- 可选（至少一个）：`name`、`width`（80-640）、`options`（整体替换 select 选项）、`allow_multiple`（person）、`formula`（仅 formula 列，经 `validateFormula` 校验）。
- 返回 `{ column }`。

### `delete_database_column`（破坏性）

- 必填：`database_id`、`column_id`。列定义移除，单元格留待后台清理。

## 视图

### `add_database_view`

- 必填：`database_id`。
- 可选：`name`、`type`（schema 枚举：`table`、`board`、`chart`、`calendar`、`gallery`；默认 `table`）。
- 返回 `{ view }`。

### `update_database_view`

- 必填：`database_id`、`view_id`。
- 可选（至少一个）：`name`、`type`（同上枚举）、`hidden`（隐藏列 id 数组）、`column_order`（列 id 数组）、`group_by`（列 id 或 `null`）、`filters`、`sorts`。
- `filters`：`[{ id, columnId, operator, value? }]`；操作符：`contains`、`not_contains`、`is`、`is_not`、`eq`、`neq`、`gt`、`gte`、`lt`、`lte`、`before`、`after`、`on_or_before`、`on_or_after`、`is_checked`、`is_not_checked`、`is_empty`、`is_not_empty`。
- `sorts`：`[{ columnId, direction: "asc" | "desc" }]`。
- 数组参数整体替换原值；需要保留旧的条件时先 `list_database_views` 读出再改。

### `delete_database_view`（破坏性）

- 必填：`database_id`、`view_id`。最后一个视图不可删除。
