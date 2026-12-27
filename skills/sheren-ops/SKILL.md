---
name: sheren-ops
description: "舍人线上服务器（shawn）运维：SSH 登录、目录布局、systemd/Docker 服务、内存上限、磁盘与监控接口、Caddy、备份与排查。用于登录服务器、重启或部署服务、查日志、看磁盘监控、处理运维告警。"
---

# Sheren 线上运维（shawn 服务器）

维护者技能：需要服务器 SSH 权限。密钥与别名见项目 `AGENTS.md`，**不要把密钥、token、env 内容写进仓库或聊天**。

## 连接

```bash
ssh shawn          # 别名：jack@47.104.193.48，端口 60022，密钥 ~/.ssh/id_ed25519
```

- 22 端口关闭；只走 60022。
- `jack` 有免密 `sudo`；`docker` 需要 `sudo docker ...`（jack 不在 docker 组）。
- 服务器：主机名 `dev`，7.3GiB 内存 + 8GiB swap，根盘 99G。

## 线上布局

| 路径 | 内容 |
|---|---|
| `/home/jack/code/{sheren-agent,agentos,bifrost,study-buddy}` | backend 服务代码 |
| `/home/shawn/code/sheren/web` | Sheren 协作服务代码（`sheren-collab`） |
| `/data/sheren/current` | Sheren Web 生产运行目录（`server.js`） |
| `/data/sheren/` | `sheren.env`、`audio`、`files`、`backups`、`postgres` 等运行数据 |
| `/data/jack/` | `bifrost/`、`study-buddy/`、`agentos/` 运行数据与 env |
| `/home/shawn/code/hapi-deployment/edge-caddy/Caddyfile` | 边缘 Caddy 配置 |

## 服务与内存上限

systemd 服务：`sheren.service`、`sheren-collab.service`、`sheren-staging.service`、`sheren-automation.timer`、`sheren-agent.service`、`sheren-pay.service`、`sheren-monitor.service`、`study-buddy.service`、`study-buddy-api.service`、`sheren-kms.service`。

**所有舍人服务/Docker 都有硬上限且禁 swap**（完整表见 `backend/README.md` 与 `sheren/docs/product/deployment-containers.md`，合计约 5016 MiB）：

- systemd：`sheren-agent` 96/128M、`sheren-pay` 48/64M、`sheren-monitor` 80/96M、`study-buddy` 36/48M、`study-buddy-api` 18/24M、`sheren-health` 12/16M、`sheren-backup` 32/48M（格式：内存/内存+swap 上限）。
- Docker：`sheren-postgres` 288M、`agentos-api` 256M、`bifrost` 640M，Jeepay 各容器（mysql8 512M、jeepaypayment 576M、jeepaymerchant 384M、jeepaymanager 384M、rocketmq-broker 576M、rocketmq-namesrv 288M、redis6 32M、nginx118 16M）。
- 不要按整机内存大半去分配额。

## 常用命令

```bash
ssh shawn 'df -h /; free -h; uptime'
ssh shawn 'systemctl status sheren sheren-collab --no-pager'
ssh shawn 'journalctl -u sheren -n 80 --no-pager'
ssh shawn 'sudo systemctl restart sheren'
ssh shawn 'sudo docker ps --format "{{.Names}}\t{{.Status}}"'
ssh shawn 'sudo docker stats --no-stream'
```

- 改内存上限：在 `backend/` 里 `sudo deploy/scripts/apply-memory-limits.sh`；改完必须 `sudo deploy/scripts/memory-audit.sh` → `MEMORY AUDIT: PASS`。
- 验证看 cgroup：`/sys/fs/cgroup/.../memory.max`、`memory.swap.max`；不要只看 `docker inspect`。
- 部署/发布流程见 `sheren-dev` skill。
- Caddy 校验：`sudo docker exec edge-caddy caddy validate --config /etc/caddy/Caddyfile`，再 reload；改配置前备份。

## 磁盘清理口径（2026-12-27 用户改）

- **Docker 镜像保留**：只保留被任何容器引用（running / stopped 都算）的镜像；**不再保留最近版本**，其余未被任何容器引用的镜像都可删（一个 Image ID 多标签算一个镜像）。删除前 `server-monitor` 会重算，整批有使用中的镜像就返回 409。
- **APK 构建产物**：服务器不保留 APK / 更新清单；旧的「舍人 Android」（`com.sheren.app`）App 与历史发布已删除，只保留「舍人 DSH Go」（`com.sheren.app.dshgo`）。APK 只发 GitHub Release，不再落服务器。
- 清理前先 `ssh shawn 'df -h /; sudo docker images --format "{{.ID}}\t{{.Repository}}:{{.Tag}}\t{{.Size}}"; sudo docker ps -a --format "{{.Names}}\t{{.Image}}"`，确认哪些镜像被容器引用；`/data/sheren` 下不少文件属 root，删要 `sudo`。
- **构建部署硬规矩（2026-12-27 用户要求）**：禁止在 shawn 服务器上编译 / 构建；能用 GitHub Actions 的一律用 GitHub Actions，通过 GitHub CLI `gh` 触发，不在本地或服务器手工编译后上传。
  - `gh` 已装在 `/usr/local/bin/gh`；本机用 `export GH_TOKEN=$(cat /root/.dsh-go/github-token)` 认证（不打印 token）。
  - **默认不直接部署（2026-12-28 用户要求）**：`server-monitor` 改完 push 到 `sheren-ai/backend` 的 `main` 后先登记 Sheren 共享区「部署台账与发布告知」<https://sheren.0xii.com/p/rb656mla>（台账 <https://sheren.0xii.com/p/8p657007>），状态「待部署」，不要自动触发部署；用户确认后在页面「最新部署告知」写清本批内容与仍待部署清单，再用 `gh workflow run backend-deploy.yml -R sheren-ai/backend --ref main -f deploy=true -f service=server-monitor` 触发 GitHub Actions 构建 + 部署；`gh run watch <run-id> -R sheren-ai/backend --exit-status` 等结果，完成后回写台账状态与时间。服务器只执行 `deploy/scripts/deploy-backend-artifact.sh` 解包、替换、重启。
  - `server-monitor` 的 Go 测试 / 编译和 `web-src` 的 `npm ci && npm run build` 都在 GitHub runner 上完成，产物由 workflow 上传到服务器。

## 监控与控制台

- 控制台：<https://sheren.0xii.com/console/?view=server&tab=disk>（服务器 → 磁盘）；监控页 `/monitor/`。
- `server-monitor` API（管理员 Cookie，host 参数 `shawn`）：
  - `GET /monitor/api/disk?host=shawn`、`POST /monitor/api/disk/refresh?host=shawn`
  - `GET /monitor/api/docker-images?host=shawn`、`POST /monitor/api/docker-images/delete?host=shawn`
  - `POST /monitor/api/docker-build-cache/prune?host=shawn`
  - `GET /monitor/api/access?host=shawn&range=24h|7d|30d|90d&page=&pageSize=...`
  - `GET /monitor/api/traffic?host=shawn`
- Jack 服务器 `123.57.173.99`（`id=xunlu`）由 shawn 通过 SSH 采集；磁盘分析、访问日志、流量明细只对 shawn 做。
- 常见排查：服务超时先看内存上限与 `journalctl`；磁盘满先看 `/data`、docker 镜像/构建缓存；监控页无数据看 `sheren-monitor` 服务。

## 备份

- 备份目录 `/data/sheren/backups`；恢复/备份脚本在 `sheren/deploy/postgres/`。
- 数据库已迁到 Docker `sheren-postgres`（只绑 `127.0.0.1:5432`），旧宿主 `postgresql@18-main` 已停用。
