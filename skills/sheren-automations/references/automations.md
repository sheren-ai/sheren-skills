# Sheren 自动化、旧账本与录音工具参数参考

来源：`web/lib/mcp.ts`（2026-12-21）。工作区级工具接受 `scope`（`personal` 默认 / `shared`）或 `workspace_id`，二选一；下表标出不带工作区选择的工具。

## 定时器（工作区级）

### `list_automations`（只读）

- 无其他必填参数；只返回当前用户在该工作区创建的定时器（`id`、`name`、`kind`、`databaseId`、`pageId`、`hour`、`weekday`、`enabled`、`nextRunAt`）。

### `create_automation`

- 必填：`name`、`kind`（`daily_row` / `weekly_report`）、`database_id`（实现当前始终必填）。
- 可选：`page_id`、`hour`（0-23，默认 8）、`weekday`（0-6，周日=0，默认 1）。
- 需要数据库结构编辑权限（`canEditStructure`）；工作区角色不能是 viewer。
- `daily_row` 每天向 `database_id` 追加一行；`weekly_report` 每周生成报告页。

### `update_automation`

- 必填：`automation_id`。
- 可选：`name`、`hour`（0-23）、`weekday`（0-6）、`enabled`（boolean，暂停/恢复）。
- 只能改自己的定时器；更新后重算 `nextRunAt`。

### `delete_automation`（破坏性）

- 必填：`automation_id`。删除定时器及 `automation_runs` 记录。

## 旧账本 entries

### `list_entries`（只读，用户级）

- 可选：`limit`（默认 100，上限 300）、`offset`（默认 0）。按时间倒序返回当前用户 entries。

### `preview_entries`（只读，用户级）

- 必填：`text`（待解析文本）。只解析为预览 entries，不写入。

### `confirm_entries`

- 必填：`entries`（`preview_entries` 返回的预览对象数组）。
- 可选：`source`（`voice` / `manual`）。把预览 entries 写入旧账本。

### `create_entry`

- 必填：`text`（自然语言文本，≤2000 字符）。
- 可选：`source`（`voice` / `manual`）、`idempotency_key`（幂等键）。解析文本并创建一条或多条 entries。

### `update_entry`

- 必填：`entry_id`。
- 可选：`title`、`body`、`done`（boolean，todo 完成态）、`confidence`（0-1）。

### `delete_entry`（破坏性）

- 必填：`entry_id`。软删除。

### `import_entries`

- 必填：`entries`（最多 500 条）。
- 可选：`source`（`voice` / `manual`）。允许导入历史时间。

### `entries_to_database`（工作区级）

- 必填：`entries`（最多 10 条）、`database_id`。
- 可选：`source`（`voice` / `manual`）。
- 追加到已有数据库行；受目标数据库的行编辑权限与隐藏列表约束。

### `review_entries`（只读，用户级）

- 可选：`week`（`YYYY-MM-DD`，该周起始日期；不传默认当前周）。
- 返回该周的 Markdown 周报。

### `export_entries`（只读，用户级）

- 无参数。导出全部旧账本 entries 为 Markdown。

## 录音 capture

### `upload_capture`

- 必填：`mime`、`content_base64`（base64 音频字节）。
- 可选：`transcript`（≤5000 字符）、`duration_ms`（0-60000）。
- 支持 WebM/OGG/MP4/WAV，最大 10 MB。

### `get_capture`（只读）

- 必填：`capture_id`。返回转写、元数据与签名音频 URL。
