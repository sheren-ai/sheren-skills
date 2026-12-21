---
name: sheren-automations
description: "通过 Sheren（舍人）MCP 管理定时器与采集：创建 daily_row / weekly_report 定时器、暂停恢复、修改时间，管理旧账本 entries（解析、预览、确认、导入、转数据库、周报、导出）以及上传/读取录音 capture。Use when working with Sheren automations, timers, legacy entries, voice captures, or periodic reports."
---

# Sheren 自动化、旧账本与录音

前提：Sheren MCP 已连接（见 `sheren-mcp`）。工具名可能被客户端加前缀（如 `sheren_`）。

## 共同规则

- 先读后写；任何写/删先给用户计划，等确认。
- 工作区默认 `scope=personal`；用户明确说项目管理/工区时才用 `scope=shared`。`scope` 与 `workspace_id` 二选一。
- 定时器只属于创建者本人（`list_automations`/`update_automation`/`delete_automation` 都按当前用户过滤）；不能操作其他成员的定时器。
- `entries` 是 **旧账本（legacy）** 能力，保留兼容。新的记录/统计需求优先建普通数据库（用 `sheren-databases` 的 `create_database` / `append_database_rows`）。

## 定时器

- 只有两种 `kind`：
  - `daily_row`：每天向指定数据库追加一行。
  - `weekly_report`：每周生成报告页。
- `create_automation`：需要 `name`、`kind`；**实现当前始终要求 `database_id`**（即使 `weekly_report` 也要传，供报告数据源使用）；可选 `page_id`、`hour`（0-23，默认 8）、`weekday`（0-6，周日=0，默认 1）。
- `update_automation`：`automation_id` 必填；可改 `name`、`hour`、`weekday`、`enabled`（暂停/恢复），会重算 `nextRunAt`。
- `delete_automation`：删除定时器并清理运行记录（破坏性）。
- MCP 不提供立即运行、重试或查看运行记录；这些只能在 Web 自动化弹窗看最近 5 条。

## 旧账本 entries

- 解析/写入：`preview_entries`（只解析不写）→ `confirm_entries`（确认预览结果）；或 `create_entry`（直接解析并创建，文本 ≤2000 字符，可带 `idempotency_key`）。
- 列表/修改：`list_entries`（最新优先，`limit` 默认 100、上限 300，`offset`）、`update_entry`（title/body/done/confidence）、`delete_entry`（软删除，破坏性）。
- 批量：`import_entries`（最多 500 条）；`entries_to_database`（最多 10 条追加到已有数据库，需目标数据库权限）。
- 输出：`review_entries`（按 `week=YYYY-MM-DD` 生成周报 Markdown，不传则本周）；`export_entries`（全部 entries 导出 Markdown，只读）。
- entries 工具是用户级/工作区数据，不带 `scope` 的工具（如 `list_entries`）操作当前用户全部 entries；`entries_to_database` 带工作区选择。

## 录音 capture

- `upload_capture`：上传 base64 音频，`mime` + `content_base64` 必填；可选 `transcript`（≤5000 字符）、`duration_ms`（0-60000）。支持 WebM/OGG/MP4/WAV，最大 10 MB。
- `get_capture`：读取转写、元数据与签名音频 URL。
- Web/Android 的点击录音与端侧 ASR 界面流程不在 MCP 内。

参数细节见 [references/automations.md](references/automations.md)。
