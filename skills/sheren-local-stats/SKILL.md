---
name: sheren-local-stats
description: "舍人AI（DSH Go 手机版）本地项目统计页：读取 data/记录/*.json 与 data/账单/支付事件.json，在 stats/ 下新建自包含 HTML 页面并接入总入口。用于把数据做成统计页/图表、新增统计卡片或排查统计页不显示。"
---

# 舍人AI 本地统计页

用于用户的个人总项目 `/root/workspace/sheren/`（`data/`、`stats/`）。代码项目在 `/root/workspace/sheren-ai/`，不要混放。

## 数据源

- `data/records/*.json`：手机使用 / 运动健康 / 欧路词典 / 抖音 / 小红书 / 账单记录；字段在 `rows[].cells`。旧中文路径 `data/记录` 已迁移，以实际存在的英文路径为准。
- `data/payments/events.json`：微信、支付宝付款事件（旧路径 `data/账单/支付事件.json`）。
- 所有数字必须来自这些文件，**不编造**；查不到就说没有数据，并写清数据口径与截至时间。

## 页面写法

1. 在 `stats/` 新建自包含 HTML（如 `stats/health-chart.html`），可 `<link rel="stylesheet" href="style.css">`。
2. 复用现有样式类：`cards`、`metric`、`card`、`navcard`、`barrow`/`barhead`/`bar`、`tablewrap`、`back`、`stamp`、`note`。
3. **不要手改 `stats/index.html`**：App 会定时/打开时重写它，手动加的卡片会被覆盖。新建的 `stats/**/*.html` 会被自动扫描并列出到总入口「AI 统计」分区。
   - 如果只是某个页面的子页、不想出现在「AI 统计」里，用 `.htm` 扩展名（App 的 `statsFiles` 只收 `.html`），子页之间用 `.htm` 相对链接即可。
4. 需要外链入口时（如服务器控制台），新建一个页面自动跳转（`<meta http-equiv="refresh">` + `location.replace` + 手动链接兜底），让 App 把它列进「AI 统计」。

## 用户偏好（2026-12-27）

- 「统计」打开就直接给数字：不要「统计总入口」大字，也不要「数据全部保存在本机」提示。
- 总览数字卡可直接点进明细；手机使用 / 运动健康 / 账单 / 抖音 / 小红书 / 欧路词典 每页都要有详细内容（趋势、排行、明细）。
- 手机页面要能一直上滑到底：页面自己拥有滚动，外层不要抢手势。
- 手机屏幕小，卡片用 2 列网格，避免横向溢出。

## 本机实时性能页（2026-12-27）

已新增 `stats/system.html`（标题「本机性能」），由 DSH 引擎里的本地插件 `local-perf` 提供实时数据；内存卡和存储卡分别可点进 `stats/system-memory.htm`、`stats/system-storage.htm`（子页用 `.htm`，避免被 App 列进「AI 统计」）。

- 插件目录：`~/.dsh/dsh-go/plugins/local-perf/`；安装：`dsh plugin --profile web add ~/.dsh/dsh-go/plugins/local-perf`（profile `web`，装上即生效）。
- 数据接口：`http://127.0.0.1:7788/api/perf`（JSON，CORS `*`）、`/api/disk`（共享存储扫描，约 60 秒缓存，`?refresh=1` 强制重扫）；支持 `?callback=fn` JSONP；同时每 2 秒写 `stats/perf.js` / `perf-v2.js`，每次扫描写 `stats/disk.js` 作为兜底。
- 页面每 2 秒轮询，依次尝试 HTTP JSON → HTTP JSONP → 本地 `perf-v2.js` / `perf.js`，并显示实时/本地快照/连接断开状态；含 CPU 使用率、内存、交换、存储、CPU/GPU/电池温度、运行时长、各核心频率、可见进程与近 2 分钟折线。
- 采集口径（本机 proot 环境）：CPU 使用率用 `/sys/devices/system/cpu/cpu*/cpuidle/state*/time` 的空闲时间增量估算（`/proc/stat` 在此环境只有空闲计数，不能当真实 CPU 使用率）；内存读 `/proc/meminfo`；存储用 `fs.statfsSync('/')`；温度读 `/sys/class/thermal/thermal_zone*`（过滤 `trip`/`bcl`/`ibat`/`vbat` 等非温度项）；运行时长读 `/proc/uptime`。
- 内存明细页只列出当前可见的本机进程（DSH 引擎、手机操控中继等）的 RSS；Android 限制普通 App 读取其他 App 内存，当前环境没有 root / Shizuku / ADB 读取通道，**不要编造微信、抖音等 App 的内存数字**。
- 存储明细页扫描 `/sdcard` 能读取的文件，按磁盘块汇总；App 名称优先取 `data/records/phone_usage_apps.json` 的 `package -> app`，再匹配常见目录（相机 / 微信 / 抖音 / 截屏等）。`/sdcard/Android/data` 当前不可读，会单独标出；设备已用减去共享存储后的剩余归为「系统 / 应用私有」，无法再按 App 细分。
- 如果引擎尚未重启而插件代码已更新，可先起一个独立进程跑新代码：`setsid nohup env LOCAL_PERF_PORT=7789 /opt/node/bin/node ~/.dsh/dsh-go/plugins/local-perf/standalone.mjs >/tmp/local-perf-7789.log 2>&1 < /dev/null &`；页面会先试 7789 再试 7788。引擎重启后 7788 会加载新代码。
- 当前环境读不到 `/proc/net/dev`、`/sys/class/power_supply`，所以网络流量与电池电量不显示；不要用估算值填充。
- 页面不要手改 `index.html`；App 下次打开/刷新统计时会把 `system.html` 列进「AI 统计」。
- App 重建统计时也会重写 `stats/style.css`，手改的 CSS 会被覆盖。`local-perf` 插件会监听 `stats/`，在每次 `style.css` 被重写后自动追加带标记 `/* local-perf: AI 统计置顶 */` 的覆盖块，用 `main` flex + 兄弟选择器（`section.cards:first-child` 及其后续 `h2` / `section.cards`）把「AI 统计」排到最上面；不要只改 `style.css` 或 `index.html`，要改就改插件里的 `STYLE_OVERRIDE` 并重启插件/引擎。

## 验证

1. 打开 `stats/index.html`，等 App 下一次刷新（通常 1 分钟内）确认新页面出现在「AI 统计」。
2. 检查页面数字与 `data/` 源文件一致；检查移动端宽度（360px 左右）不横向滚动。
3. 本机性能页：`node -e "fetch('http://127.0.0.1:7788/api/perf').then(r=>r.json()).then(console.log)"` 应返回 `cpu`/`memory`/`storage`/`temps`；`stat -c '%y' stats/perf.js` 应在 2 秒内变化。
4. 存储明细：`node -e "fetch('http://127.0.0.1:7788/api/disk').then(r=>r.json()).then(d=>console.log(d.shared.total,d.shared.apps.slice(0,5),d.privateRemainder))"`；`stats/disk.js` 应在扫描后生成。
