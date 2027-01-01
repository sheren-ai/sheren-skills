---
name: sheren-darktest
description: 舍人发布前暗测门禁（Jack 服务器 123.57.173.99）。用于查看/运行舍人发布前安全门禁、理解暗测服务部署、补安全检查或排查「发布被安全门禁拦了」。自动部署 watcher 在每个 tag 发布前经 SSH 调用它；APP 产物另有签名/清单校验。
---

# 舍人暗测（发布前安全门禁）

2027-01-01 用户定：**每次发布前必须执行**。服务部署在 Jack 服务器
（123.57.173.99，原「寻路之光」）`/opt/sheren-darktest`；代码在
`external/backend/deploy/darktest/`。

## 发布链路

- `external/backend/deploy/local-auto-deploy/watch.py` 的 `process_tag()`：
  `security_gate.run_darktest_gate(project, tag, sha)` → 经 root SSH 调
  `/opt/sheren-darktest/darktest.py client ...`。
- `verdict` 不是 `PASS`、SSH 不通、服务错 → 抛 `SecurityGateError` → 该 tag 记
  `failed`，不构建、不发布（失败关闭）。重试见 `--retry-failed`。
- APP：`build_app()` 构建后、上传 GitHub 前跑 `verify_apk_artifact()`：包名
  `com.sheren.app.dshgo`、versionName/Code、debuggable=false、allowBackup=false、
  usesCleartextTraffic≠true、签名证书 SHA-256 必须是
  `9d8080a5…784d`（完整值在 `security_gate.py`，换签要改代码 + 评审）。
- 手动：
  `python external/backend/deploy/local-auto-deploy/security_gate.py --project web --tag web-vX --sha <sha>`
  或 `--apk <apk> --version 0.7.62 --version-code 71`。

## 服务

- systemd：`sheren-darktest.service`（常驻，**只监听 127.0.0.1:18787**，Bearer token，
  token `0600` 在服务器，不入 git）、`sheren-darktest-audit.timer`（每天 04:30 只读基线）。
- 用户 `sheren-darktest`；`MemoryMax=128M`、`ProtectSystem=strict`、只能写 `state/`。
- API：`GET /healthz`；`POST /api/v1/run` `{project,tag,sha}`；`GET /api/v1/latest`；
  `GET /api/v1/runs`（需 Bearer）。
- 报告：服务器 `/opt/sheren-darktest/state/runs/*.json`、`latest.json`（保留 200 次）；
  本地 `state/state.json` 的 tag 记录里有 `securityGate` 摘要。

## 当前自动检查（2027-01-01）

- TLS 1.0/1.1 拒绝、1.2/1.3 可用；证书 >14 天；HTTP→HTTPS；首页 200。
- 敏感文件（`/.git/config`、`/.env`、`/server-status`、`/backup.zip` 等）不可读。
- 未登录访问 session / pages / databases / database rows / MCP / Bifrost / AgentOS
  必须 401/403；CORS 不回显任意 Origin。
- 数据库/管理端口：5432、3306、6379、9090、8787、1053 等不可从公网到；
  公网仅 80 / 443 / 60022。
- `app`：dshgo-latest 清单字段、GitHub HTTPS、sha256、sizeBytes 与 HEAD 一致。
- 2027-01-01 实测：14 PASS、0 FAIL、1 SKIP。**次数不是覆盖**：
  `coverage.authed_canary` 是 SKIP。
- **开源深度扫描**：ProjectDiscovery Nuclei v3.11.1 + templates v10.5.5（14,933 模板已装）。
  `nuclei_scan.py` 跑 `http/misconfiguration`、`http/exposures` 的 critical/high 模板
  （模板 v10.5.5 下 509 个），排除 intrusive/dos/fuzz/bruteforce/default-logins/headless 等；
  限速 3 请求/秒、并发 3、`-max-time 10m`；只保存精简元数据，不存 curl/原始 HTTP/提取物。
  其余 14k 模板已安装未启用，将来可加「全量扫描」。
  报告 `state/deep/*.json` + `state/deep-latest.json`。
- **后台入口**：`/console/?view=security`「基础设施 → 安全检测」（`security-view.jsx`）：
  状态卡 + 一键快检 + Nuclei 深扫（异步 job）+ 检查明细 + findings + 记录。
  `sheren-agent` 的 `/api/security/darktest/{status,quick,deep,job}` 管理员接口经专用 root SSH key
  `/home/jack/.ssh/sheren_darktest` 调 Jack `ssh_gateway.py`（forced command；只允许 status/runs/run/deep）。
- **外部展示**：`https://sheren.0xii.com/security`（公开只显示状态/计数/引擎，不暴露证据和 findings）；
  Next.js 服务端读 `sheren-agent /api/security/public`（缓存 `status-cache.json`）。

## 覆盖缺口（别误报成「全测了」）

- **带登录态的 AI 提示注入 / 跨租户越权 / DB 写穿越没有自动测**：需要用户授权的专用
  测试租户（及其 Bifrost key）——这是下一步，不是已做。
- 不做 fuzzing / 爆破 / 写操作 / 破坏性利用；只读低速探针，和 `sheren-security-audit`
  的深度源码审计互为补充。
- 从外网黑盒不能证明字段级权限 / 分享 token 等源码问题，必须靠回归测试。

## 加检查 / 改完

- 在 `darktest.py` 的 `build_checks()` 加永久 check（只读、低速率、无密钥输出）；
  改完 `python -m py_compile darktest.py security_gate.py watch.py`。
- 上传 `/opt/sheren-darktest/darktest.py` → 以 root 运行 `systemctl restart sheren-darktest`。
- 系统规则：`AGENTS.md`「发布前安全门禁」；详细运行手册
  `external/backend/deploy/darktest/README.md`。
