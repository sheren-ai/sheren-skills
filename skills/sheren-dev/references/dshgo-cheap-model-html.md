# DSH Go 安卓：便宜模型 / 端侧模型 / HTML 预览速查

2027-01-01 源码查证（0.7.61 快照），未真机验证；用于回答「能不能在手机上用便宜模型做 HTML 记账」。

## 模型渠道

- 「设置 › 模型」页（`app/lib/ui/providers/providers_page.dart`）：官方 舍人AI / 订阅 / 自定义 / 第三方。自定义「添加渠道」表单（`provider_form_page.dart`）有兼容协议（OpenAI / OpenAI Responses / Anthropic）、Base URL、API Key、模型。
- `app/lib/state/providers_state.dart` 的 `baseUrlError` 接受 http(s) 且 host 非空 → `http://127.0.0.1:<port>/v1` 合法；`openai-completions` 是现成协议。
- 模型页顶部 `NewChatDefaultsCard` 可设新对话默认模型；聊天框模型胶囊也能切模型和思考深度（不思考 / 最低 / 低 / 中 / 高 / 最高）。
- 舍人AI 渠道：登录后 `GET /api/llm/virtual-key` 下发模型列表；当前服务器配置 `SHEREN_LLM_MODELS=deepseek-v4.1-flash,deepseek-v4.1-flash-1214`。按量计费 ¥1 = 100 万 tokens（输入 + 输出，按 `usage.total_tokens` 扣，见 `web/app/billing/page.tsx`）。
- DeepSeek 官方作自定义渠道：Base URL `https://api.deepseek.com`（OpenAI 格式）、模型 `deepseek-flash`、支持 Tool Calls / 1M 上下文。官方价（2027-01）：空闲时段输入 ¥1/M（缓存命中 ¥0.02/M）、输出 ¥4/M；高峰时段为 2 倍（工作日 9:00–12:00、14:00–18:00 为高峰，其余及周末 / 法定节假日为空闲）。

## 端侧本地模型（现状）

- APK 自带 `llama.cpp`（`SuperbrainLlmPlugin` + `libllama-server.so`），`SuperbrainLocalLlm` 监听 `127.0.0.1:8081`。
- 下载的模型是 `Qwen2.5-1.5B-Instruct Q4_K_M`（约 1.1 GB），`--ctx-size 4096`；只用于超脑 / 伴侣的今日总结、主动关心话术、聆听转写分析。
- 每次调用 `start` → `chat` → `finally stop`，不是常驻；不在主聊天模型目录，也没有工具调用。不能当作 DSH Agent 的本地模型。
- 要真用端侧 Agent：需外挂常驻的 OpenAI 兼容本地服务（如 Termux + llama.cpp）再用「自定义」渠道接回（localhost 合法）；未真机验证。DSH Agent 需要长上下文 + 多轮工具调用，小模型稳定性另说。

## HTML 预览

- `app/lib/ui/chat/artifact_preview.dart`：`.html` / `.htm` → `PreviewMode.web`（WebView），页面从文件所在目录加载；打开预览后监听工作区文件变化，自动重载。
- 聊天回复里的 ```` ```html ```` 代码块 / ```` ```dsh-app ```` mini app 也会渲染为可交互 WebView（`html_block.dart` / `dsh_ui_app_view.dart`）。
- 长期账本应落项目文件（例如 `ledger.html`，自包含数据、不依赖外网 / CDN），不要只留聊天代码块；规则可写进项目 `AGENTS.md`，新对话照样能读旧数据。

## 给低模型加确定性工具（MCP / 项目 skill）

- **项目技能**：`<项目>/.dsh/skills/<name>/SKILL.md`（按会话目录读；upstream 测试 fixture 用 `work/.dsh/skills/project-direct/SKILL.md`）。App 的「技能」页列 `skills/list`，输入 `/name` 调用；项目 `AGENTS.md` 里写一句强制先读 skill。
- **本地 MCP**：插件 › 已安装 › 「连接器与 MCP」页可添加 Host MCP（`mcp_manager.servers`）。表单支持「远程地址」与「本地命令」stdio，字段 `command` / `args` / `env` / `cwd`；提示「命令以你的权限在主机上运行，不在沙箱里」。两种入口：「添加 MCP 服务器」（custom MCP 可管理时）和「添加到主机设置」都带本地命令表单。
- **runtime 环境**：rootfs 自带 `/usr/local/bin/node`（Node 24 symlink）与 `/usr/local/bin/python3`；可写零依赖单文件 Node MCP（stdio JSON-RPC）。
- **低模型防错做法**（2027-01-01 设计，未实现未真机）：模型只抽取字段 → `draft_add` 校验并返回待确认清单 → 用户确认后 `confirm`（幂等、原子追加）→ 代码按整数分计算汇总并生成 HTML；模型不得手改 JSONL / HTML、不得心算。金额用字符串转整数分，日期缺省由工具按本地时区取今天，重复记录告警；工具报错原样处理。
