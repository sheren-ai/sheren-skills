---
name: sheren-mcp
description: "Sheren（舍人）MCP 接入与工具路由。用于配置或调试 Sheren MCP endpoint/token/key，读取 ~/.config/sheren/config.yaml，选择 personal/shared 工作区，决定调用哪个 Sheren 工具，或查询 Sheren 的 67 个 MCP 工具。Use when connecting to or calling Sheren MCP, setting up a Sheren token/key, or choosing Sheren tools."
---

# Sheren MCP

Sheren（舍人）是 Notion 形状的 AI 工作台。外部 Agent 通过 `POST <url>/mcp` 读写页面、数据库、协作与自动化数据。

## 连接

- 端点：`<url>/mcp`。`url` 从 `~/.config/sheren/config.yaml` 读，默认 `https://sheren.0xii.com`。
- 配置文件（权限 600，不提交、不打印内容）：

```yaml
url: https://sheren.0xii.com
mcp_key: shm_...
# 首方 SSO 场景可用 session_token 代替 mcp_key
# session_token: ...
```

- 鉴权头：`Authorization: Bearer <mcp_key>` 或 `X-Sheren-Key: <mcp_key>`；`session_token` 也走 Bearer。`/mcp` 只认这些凭证，其它 `/api/*` 与页面只认 Cookie。
- 请求：`Content-Type: application/json`；无状态 Streamable HTTP；`GET`/`DELETE` 返回 405；最大请求体 16 MiB（用于 base64 上传）。
- 协议：支持 2026-07-28 无状态协议与 2025-era 客户端。客户端可能给工具名加前缀（如 `sheren_`），以 `tools/list` 为准。
- Key 在 Sheren `/account` 创建（`shm_` 开头，7 天/30 天/永久，最多 20 个有效 Key，可关闭 MCP 开关）。没有 Key 或 Key 失效时，让用户到 `/account` 创建或重新启用；不要索要或复述 Key 明文。

## 标准流程

1. **定位目标**：`list_workspaces` 拿个人/共享工作区；再按需 `list_pages`、`list_databases`、`search_workspace`、`list_sidebar`。
2. **读取现状**：`read_page`、`read_database`、`list_page_blocks`、`list_comments` 等只读工具。先读后写。
3. **写前计划**：任何非只读工具，先向用户说明目标对象、要改的参数和影响，等用户确认后调用。删除、`write_page_content`（replace）、撤销分享、删除列/视图等破坏性操作要单独点名。
4. **执行**：按对应 skill 的 reference 选工具和参数。
5. **校验**：写完用只读工具读回；检查 `truncated`、`has_more`、`nextRunAt` 等返回字段。

## 工作区选择

- 工作区级工具二选一：`scope`（`personal` 默认，个人空间；`shared`，项目管理工作区）或 `workspace_id`。不能同时传。
- 默认只写个人空间。只有用户明确说“项目管理”“工区”“shared”时才用 `scope=shared`。
- `list_workspaces` 返回 `personal_workspace`、`workspaces`、`shared_workspace_id`、`shared_workspace_ok`。`shared_workspace_ok=false` 时不要猜共享区 id，提示用户在个人中心重建 MCP Key（创建 Key 会自动加入共享工作区）。

## 协议与错误

- 工具错误以 `isError: true` 文本返回；先读错误信息再决定是否重试，不要盲目重复写操作。
- `401`：Key 缺失/过期/吊销/格式错、MCP 开关关闭或 session 过期。去 `/account` 检查 Key 与 MCP 开关。
- `403`：带 `Origin` 的请求与 Host 不同源；非浏览器 MCP 客户端不要带 `Origin`。
- `415`：`Content-Type` 不是 `application/json`。
- `429`：超过 600 次/分钟/用户；退避后重试。
- 权限拒绝、对象不存在、未知列、隐藏字段等错误直接返回给用户，不要换工作区绕过。
- 列表工具分页并可能截断：`list_pages` 默认 100、上限 300；`read_database` 默认 200、上限 500；`list_page_blocks` 默认 100、上限 500；`search_workspace` 默认 20、上限 100。根据 `total`、`truncated`、`has_more`、`*_truncated` 决定翻页或缩小范围。

## 工具索引

| 资源域 | 使用 skill | 工具数 |
|---|---|---|
| 页面、块、评论、搜索、文件、别名、收藏、侧栏 | `sheren-pages` | 24 |
| 数据库、列、行、视图 | `sheren-databases` | 14 |
| 工作区、邀请、页面成员、分享链接 | `sheren-collab` | 13 |
| 定时器、旧账本 entries、录音 capture | `sheren-automations` | 16 |

完整 67 个工具名称与风险注解：[references/tools.md](references/tools.md)。

风险注解来自工具定义：`readOnlyHint=true` 为只读；`destructiveHint=true` 为破坏性；其余为非只读写操作。调用前以 `tools/list` 返回的实际 schema 为准。
