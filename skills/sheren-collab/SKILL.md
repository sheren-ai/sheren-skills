---
name: sheren-collab
description: "通过 Sheren（舍人）MCP 管理协作：工作区、7 天邀请链接、页面级成员权限、公开分享链接（密码/有效期/撤销）。用于邀请成员加入工作区、给页面设置 viewer/commenter/editor、创建或撤销公开分享链接。Use when working with Sheren workspaces, invites, page members, permissions, or public share links."
---

# Sheren 工作区与协作

前提：Sheren MCP 已连接（见 `sheren-mcp`）。工具名可能被客户端加前缀（如 `sheren_`）。

## 共同规则

- 先读后写；任何写/删先给用户计划，等确认。分享链接会让页面可被公开访问，创建前明确确认页面内容适合公开。
- 工作区默认 `scope=personal`；用户明确说项目管理/工区时才用 `scope=shared`。`scope` 与 `workspace_id` 二选一。
- 权限边界沿用 Sheren 原有模型：邀请需 owner/admin；页面成员管理需 `canManagePageMembers`（通常页面编辑权限）；分享链接管理需相应页面权限。权限不足会直接报错，不要换空间绕过。

## 工作区与邀请

- `list_workspaces`：看个人空间、可访问工作区、`shared_workspace_ok`。
- `create_workspace`：建新工作区（自带欢迎页）。
- `create_workspace_invite`：创建 7 天邀请链接，`role` 为 `admin`/`member`/`viewer`，可传 `email` 让服务端发邀请邮件。实现有每小时 10 次的邀请限流。
- `accept_workspace_invite`：用邀请 token 加入工作区。

## 页面成员

- `list_page_members`：列出页面级成员权限覆盖（需编辑权限）。
- `add_page_member`：按工作区成员邮箱设置页面角色 `viewer`/`commenter`/`editor`。
- `update_page_member`：按 `user_id` 改角色。
- `remove_page_member`：移除页面级权限覆盖（破坏性）。
- 工作区成员列表/改角色不在 MCP 工具面内；需要用户 id 时先 `list_page_members` 或让用户在页面上添加。

## 公开分享链接

- `list_page_share_links`：列出页面有效分享链接。
- `create_page_share_link`：`permission` 为 `view`/`edit`；可加 `label`、`expires_in_days`（0-365，0 或不传=不过期）、`password`（6-128 字符）。建议敏感页面加密码和有效期。
- `update_page_share_link`：改权限、标签、期限、密码；密码传空字符串移除密码，`expires_in_days=0` 移除期限。
- `revoke_page_share_link`：撤销一条链接。
- `revoke_all_page_share_links`：撤销页面全部公开链接（含旧链接），破坏性。
- 解锁密码分享属于浏览器访客流程，MCP 不处理。

参数细节见 [references/collab.md](references/collab.md)。
