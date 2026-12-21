---
name: sheren-pages
description: "通过 Sheren（舍人）MCP 管理页面、块、评论、搜索、文件、文本别名、收藏与侧栏。用于创建/读取/编辑 Sheren 页面，按块局部编辑以保留数据库与嵌入块，处理评论、附件、别名或侧栏顺序。Use when working with Sheren pages, blocks, comments, workspace search, files, aliases, favorites, or sidebar."
---

# Sheren 页面与块

前提：Sheren MCP 已连接。未连接时先按 `sheren-mcp` 配置 `~/.config/sheren/config.yaml`。工具名可能被客户端加前缀（如 `sheren_`）。

## 共同规则

- 先读后写；任何写/删操作先给用户计划，等确认再执行。
- 工作区默认 `scope=personal`；只有用户明确说项目管理/工区时才用 `scope=shared`。`scope` 与 `workspace_id` 二选一。
- `update_page` 只改标题、图标、封面 URL，不改正文。正文写入另走下方路径。

## 页面正文：两种写法

| 场景 | 工具 |
|---|---|
| 新建页面后用 Markdown 填正文、整页重写、末尾追加普通块 | `write_page_content` |
| 修改已有段落/标题/列表/引用等单个块，保留其它块与自定义块 | `list_page_blocks` + `update_page_block` |

- `write_page_content`：Markdown 转 BlockNote 块。`mode=replace`（默认）清空整页正文，**会丢失** `database`、`pageLink`、`webEmbed`、`file`、`callout` 等自定义块；`mode=append` 追加普通块。破坏性工具，调用前确认。
- `update_page_block`：按稳定 `block_id` 原地修改。保留块 id、类型、子块、其它块与自定义块。`text` 把该块内联内容替换为纯文本（去掉该块原有加粗/链接/颜色等格式），只支持 inline/plain 内容块；`props` 按块 schema 严格校验，未知/不适用/不可变属性（`id`、`type`）会报错。`text` 与 `props` 至少传一个。
- `text` 是纯文本，表格、`database`、`pageLink`、`webEmbed`、`file` 等 `content: "none"` 块不能传 `text`。
- `read_page` 只给元数据与纯文本正文；要拿 `block_id`、块类型、props、内联结构用 `list_page_blocks`。

## 常用流程

1. **新建页面**：`create_page` → `write_page_content`（Markdown）→ `read_page` 读回确认。
2. **局部改正文**：`list_page_blocks` → 找到 `block_id` → `update_page_block` → 再 `list_page_blocks` 确认。
3. **评论**：`list_comments` → `create_comment`（`body` 1-2000 字；回复传 `parent_id`，块锚点传 `block_id`，引用传 `quote` ≤200 字）→ 需要时 `update_comment` 设 `resolved`。
4. **附件**：`upload_file`（`content_base64`，≤8 MB，MIME 与扩展名都会校验）→ `list_files` 查文件 id → `download_file` 取 base64。删除用 `delete_file`（破坏性）。
5. **搜索**：`search_workspace` 按文本搜页面、数据库行、评论；MCP 不支持 Web 端的创建者/日期/类型筛选。
6. **别名/收藏/侧栏**：`set_alias`/`delete_alias`；`set_favorite`；`move_sidebar_item`（`parent_id: null` 移到顶层，`before`/`after` 排序）。

## 分页与截断

- `list_pages`：`limit` 默认 100、上限 300；看 `total`、`truncated`。
- `list_page_blocks`：`limit` 默认 100、上限 500；`max_depth` 默认 20、上限 50；看 `has_more`、`truncated`、`depth_truncated`、`text_truncated`、`content_truncated`。单块 `text` 截断到 2000 字符，`content` 约 4000 字符预算。
- `search_workspace`：`limit` 默认 20、上限 100。

参数细节见 [references/pages.md](references/pages.md)。
