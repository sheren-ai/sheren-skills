---
name: sheren-databases
description: "通过 Sheren（舍人）MCP 管理数据库、列、行和视图：建库、建列、追加/更新/删除行、创建与配置 table/board/chart/calendar/gallery 视图、筛选与排序。用于 Sheren 数据库建模、填数据、改视图或排查字段写入错误。Use when working with Sheren databases, columns, rows, views, filters, sorts, relations, formula, or rollups."
---

# Sheren 数据库

前提：Sheren MCP 已连接（见 `sheren-mcp`）。工具名可能被客户端加前缀（如 `sheren_`）。

## 共同规则

- 先读后写：先 `read_database` 拿列定义、列 id、select 选项 id、视图定义与行 id，再写。任何写/删先给用户计划，等确认。
- 工作区默认 `scope=personal`；用户明确说项目管理/工区时才用 `scope=shared`。`scope` 与 `workspace_id` 二选一。
- 行数据用**列名**作 key（不是列 id）；`cells` 里出现未知列会报错。
- 已隐藏的字段、计算列（`created_time`、`last_edited_time`、`formula`、`rollup`）不可写，会返回错误；写 relation 列前确认反向数据库也有行编辑权限。
- 行写入需要数据库行编辑权限；列/视图/删除数据库需要结构编辑权限；删除数据库只允许创建者或工作区 admin/owner。

## 列类型与单元格值

支持列类型：`text`、`number`、`select`、`multi_select`、`date`、`checkbox`、`person`、`url`、`email`、`phone`、`created_time`、`last_edited_time`、`formula`、`relation`、`rollup`。

| 类型 | 写入值 |
|---|---|
| `text` / `url` / `email` / `phone` | 字符串；空字符串归一为 null |
| `number` | 数字（或可转数字的字符串） |
| `checkbox` | boolean |
| `date` | `YYYY-MM-DD` |
| `select` / `multi_select` | option id 字符串 / option id 数组；从 `read_database` 的 `columns[].options[].id` 取 |
| `person` | 工作区 user id 数组（单人会截断为首个 id） |
| `relation` | 目标行 id，单关联用字符串、多关联用数组 |
| `created_time` / `last_edited_time` / `formula` / `rollup` | 只读，不能写 |

注意：

- 用字符串创建 select 选项会生成新 option id；创建后 `read_database` 读出 id 再写单元格。替换 `options` 后旧单元格可能指向旧 option id。
- `create_database` 的列只支持 `name`、`type`、`options`、`allow_multiple`（person）；不能配置 relation/rollup 列（会报缺少配置）。已有 relation/rollup 列可以读写其值/只读计算值；需要新建时让用户在 Web 端操作。
- formula 列可先建 `type=formula` 列，再用 `update_database_column` 传 `formula` 表达式（服务端校验表达式）。
- `read_database` 默认返回 200 行、上限 500；`truncated=true` 时用 `offset` 翻页。查看被成员隐藏的字段不会出现在返回里。

## 视图

- MCP 只支持 `table`、`board`、`chart`、`calendar`、`gallery` 五种视图（产品 UI 另有 list/timeline/form）。
- `add_database_view` 只传类型和可选名称；详细配置用 `update_database_view`：`name`、`type`、`hidden`（列 id 数组）、`column_order`（列 id 数组）、`group_by`（列 id 或 null）、`filters`、`sorts`。
- `filters` 是数组，元素形如 `{ id, columnId, operator, value? }`；支持的操作符：`contains`、`not_contains`、`is`、`is_not`、`eq`、`neq`、`gt`、`gte`、`lt`、`lte`、`before`、`after`、`on_or_before`、`on_or_after`、`is_checked`、`is_not_checked`、`is_empty`、`is_not_empty`。`sorts` 元素形如 `{ columnId, direction: "asc" | "desc" }`。传入数组会整体替换原配置。
- 图表/日历/看板的详细配置（图表类型、坐标轴、日历日期列等）不在 MCP 工具面内。
- 最后一个视图不能删。

## 常用流程

1. **建库并填数**：`create_database`（列 + 可选初始行，自动带一个默认“名称”文本列）→ `read_database` 确认列 id/选项 id → `append_database_rows`。
2. **改一行**：`read_database` 找 `row_id` → `update_database_row` 只传要改的列名 → 读回确认。
3. **改视图**：`list_database_views` 拿 `view_id` → `update_database_view` → `read_database` 看 `views` 确认。
4. **删库/删列/删视图/删行**：破坏性操作，先说明影响并确认。

完整参数见 [references/databases.md](references/databases.md)。
