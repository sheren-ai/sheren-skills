---
name: sheren-local-stats
description: "舍人AI（DSH Go 手机版）本地项目统计页：读取 data/记录/*.json 与 data/账单/支付事件.json，在 stats/ 下新建自包含 HTML 页面并接入总入口。用于把数据做成统计页/图表、新增统计卡片或排查统计页不显示。"
---

# 舍人AI 本地统计页

用于用户的个人总项目 `/root/workspace/sheren/`（`data/`、`stats/`）。代码项目在 `/root/workspace/sheren-ai/`，不要混放。

## 数据源

- `data/记录/*.json`：手机使用 / 运动健康 / 欧路词典 / 抖音 / 小红书 / 账单记录；字段在 `rows[].cells`。
- `data/账单/支付事件.json`：微信、支付宝付款事件。
- 所有数字必须来自这些文件，**不编造**；查不到就说没有数据，并写清数据口径与截至时间。

## 页面写法

1. 在 `stats/` 新建自包含 HTML（如 `stats/health-chart.html`），可 `<link rel="stylesheet" href="style.css">`。
2. 复用现有样式类：`cards`、`metric`、`card`、`navcard`、`barrow`/`barhead`/`bar`、`tablewrap`、`back`、`stamp`、`note`。
3. **不要手改 `stats/index.html`**：App 会定时/打开时重写它，手动加的卡片会被覆盖。新建的 `stats/**/*.html` 会被自动扫描并列出到总入口「AI 统计」分区。
4. 需要外链入口时（如服务器控制台），新建一个页面自动跳转（`<meta http-equiv="refresh">` + `location.replace` + 手动链接兜底），让 App 把它列进「AI 统计」。

## 用户偏好（2026-12-27）

- 「统计」打开就直接给数字：不要「统计总入口」大字，也不要「数据全部保存在本机」提示。
- 总览数字卡可直接点进明细；手机使用 / 运动健康 / 账单 / 抖音 / 小红书 / 欧路词典 每页都要有详细内容（趋势、排行、明细）。
- 手机页面要能一直上滑到底：页面自己拥有滚动，外层不要抢手势。
- 手机屏幕小，卡片用 2 列网格，避免横向溢出。

## 验证

1. 打开 `stats/index.html`，等 App 下一次刷新（通常 1 分钟内）确认新页面出现在「AI 统计」。
2. 检查页面数字与 `data/` 源文件一致；检查移动端宽度（360px 左右）不横向滚动。
