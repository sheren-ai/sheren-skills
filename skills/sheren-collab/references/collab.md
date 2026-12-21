# Sheren 协作工具参数参考

来源：`web/lib/mcp.ts`（2026-12-21）。工作区级工具接受 `scope`（`personal` 默认 / `shared`）或 `workspace_id`，二选一；`accept_workspace_invite` 例外，不需要工作区选择。

## 工作区

### `list_workspaces`（只读）

- 无参数。
- 返回 `personal_workspace`（`{id,name}`）、`workspaces`（含 role）、`shared_workspace_id`、`shared_workspace_ok`。
- 共享区不可用（`shared_workspace_ok=false`）时，提示用户在个人中心重建 MCP Key。

### `create_workspace`

- 必填：`name`。
- 新工作区带欢迎页；创建者为该工作区成员。

### `create_workspace_invite`

- 可选：`role`（`admin` / `member` / `viewer`）、`email`（可选的收件邮箱，提供则发邀请邮件）。
- 返回 7 天邀请链接；仅 owner/admin 可创建；每用户每小时 10 次限流。

### `accept_workspace_invite`

- 必填：`token`（邀请 token）。加入对应工作区。

## 页面成员

### `list_page_members`（只读）

- 必填：`page_id`。需要页面编辑访问权限。

### `add_page_member`

- 必填：`page_id`、`email`（工作区成员邮箱）。
- 可选：`role`（`viewer` / `commenter` / `editor`）。
- 只接受已是工作区成员的用户；设置页面级角色覆盖。

### `update_page_member`

- 必填：`page_id`、`user_id`、`role`（`viewer` / `commenter` / `editor`）。

### `remove_page_member`（破坏性）

- 必填：`page_id`、`user_id`。移除页面级权限覆盖。

## 公开分享链接

### `list_page_share_links`（只读）

- 必填：`page_id`。

### `create_page_share_link`

- 必填：`page_id`。
- 可选：`permission`（`view` / `edit`）、`label`、`expires_in_days`（0-365；0 或省略=不过期）、`password`（6-128 字符）。
- 分享链接让匿名访客可按 `view`/`edit` 权限访问页面。调用前确认页面内容是否适合公开。

### `update_page_share_link`

- 必填：`page_id`、`link_id`。
- 可选：`permission`（`view` / `edit`）、`label`、`expires_in_days`（0-365；0 移除期限）、`password`（新密码；空字符串移除密码）。

### `revoke_page_share_link`（破坏性）

- 必填：`page_id`、`link_id`。

### `revoke_all_page_share_links`（破坏性）

- 必填：`page_id`。撤销该页面全部公开分享链接，包括旧链接。
