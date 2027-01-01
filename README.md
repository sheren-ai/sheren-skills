# sheren-skills

舍人（Sheren）的 Agent Skills 集合。把 Sheren 的产品能力封装成可安装、可发布的 skill，让外部 Agent 通过 Sheren MCP 读写页面、数据库、协作与自动化。

- Sheren：<https://sheren.0xii.com>
- Sheren MCP：`POST https://sheren.0xii.com/mcp`
- 当前覆盖：67 个 MCP 工具
- 能力盘点与后续候选：[docs/capabilities.md](docs/capabilities.md)

## Skills

| Skill | 用途 | MCP 工具 |
|---|---|---|
| [sheren-mcp](skills/sheren-mcp/SKILL.md) | 接入 MCP、鉴权、配置、工作区选择、写前确认、67 工具索引 | 索引 |
| [sheren-pages](skills/sheren-pages/SKILL.md) | 页面、块级编辑、评论、搜索、文件、别名、收藏/侧栏 | 24 |
| [sheren-databases](skills/sheren-databases/SKILL.md) | 数据库、列、行、视图、筛选排序 | 14 |
| [sheren-collab](skills/sheren-collab/SKILL.md) | 工作区、邀请、页面成员、公开分享链接 | 13 |
| [sheren-automations](skills/sheren-automations/SKILL.md) | 定时器、旧账本 entries、录音 capture | 16 |

## 维护者技能（需要仓库/服务器权限）

| Skill | 用途 |
|---|---|
| [sheren-dev](skills/sheren-dev/SKILL.md) | 舍人仓库开发与发布：拉取/推送、Web/Android 构建测试、文档与原型 1:1、部署与内存上限审计 |
| [sheren-ops](skills/sheren-ops/SKILL.md) | shawn 服务器运维：SSH、systemd/Docker 服务、监控、内存上限、Caddy、备份 |
| [sheren-local-stats](skills/sheren-local-stats/SKILL.md) | 舍人AI 本地项目统计页：读 `data/`、写 `stats/` 页面，自动收录到「AI 统计」 |
| [sheren-ios](skills/sheren-ios/SKILL.md) | Windows 上用 iloader 给 iPhone 装舍人 iOS IPA：`-20970` / `-20209`、iTunes / Apple Mobile Device 依赖、信任证书与开发者模式 |
| [sheren-darktest](skills/sheren-darktest/SKILL.md) | 发布前暗测门禁：Jack 服务器上的只读安全服务、每次发布前必过、APK 签名/清单校验、当前覆盖与缺口 |

维护者技能只包含流程与路径，不含密钥/token；沉淀规则见舍人代码项目 `AGENTS.md`。

## 安装

把 `skills/` 下的目录复制或软链到你的 Agent skills 目录（本机 DSH 使用 `~/.agents/skills/`）：

```bash
git clone https://github.com/sheren-ai/sheren-skills.git
cd sheren-skills
for d in "$PWD"/skills/*/; do
  ln -sfn "${d%/}" "$HOME/.agents/skills/$(basename "$d")"
done
```

`~/.agents/skills/` 里已有同名真实目录时，先移走再建软链，或改为复制整个 skill 目录。

## 配置

1. 登录 Sheren，在 `/account` 创建 MCP Key（`shm_` 开头，7 天 / 30 天 / 永久）。
2. 写入 `~/.config/sheren/config.yaml`（权限 600，不要提交）：

```yaml
url: https://sheren.0xii.com
mcp_key: shm_...
# 首方 SSO 场景可用 session_token 代替 mcp_key
# session_token: ...
```

3. 在 MCP 客户端里加 HTTP MCP server：地址 `<url>/mcp`，请求头 `Authorization: Bearer <mcp_key>`、`Content-Type: application/json`。

`/mcp` 只用于 MCP；其它 `/api/*` 和页面只认 Cookie。Key 不要写进仓库、日志或聊天记录。

## 使用约定

- 先读后写。任何写/删操作先给计划，等用户确认再执行。
- 工作区默认个人空间（`scope=personal`）。只有用户明确说项目管理/工区时才写 `scope=shared`。`scope` 与 `workspace_id` 二选一。
- 页面正文：修改已有块用 `list_page_blocks` + `update_page_block`；整页 Markdown 重写才用 `write_page_content`，其 `mode=replace` 会清掉 `database`、`pageLink`、`webEmbed`、`file`、`callout` 等自定义块。
- 工具名可能被客户端加前缀（如 `sheren_`）；以 `tools/list` 返回为准。

## 范围与维护

- 本仓库只包含 Agent Skills 与说明文档，不包含 Sheren 源码。
- 工具清单来源：Sheren 仓库 `web/lib/mcp.ts`；产品能力来源：`docs/product/`、`AGENTS.md`。更新 MCP 工具时同步更新 `skills/*/references/` 和 [docs/capabilities.md](docs/capabilities.md)。
- **舍人经验统一回写本仓库（2026-12-29 用户要求）**：凡是关于舍人的经验、踩坑、操作流程，都写进对应 skill 的 `SKILL.md` / `references/`，不要只留在个人 notes 或对话；先补已有 skill，成体系时新建 skill 并在上表登记。
