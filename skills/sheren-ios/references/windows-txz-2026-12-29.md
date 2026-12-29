# 2026-12-29 · TXZ 实测：Windows 上装舍人 iOS 0.7.53

环境：Windows 11（TXZ）+ iPhone 16.7.16（国行，设备名 "HUAWEI"的 iPhone）；工具 iloader 2.4.8。

## 走过的弯路（下次不要重复）

1. 先走 AltStore Classic 路线：从 Microsoft Store 装 iTunes 12.13.12.3。
   - iTunes 登录报「验证失败：连接 Apple 账户服务器时出错」；根因是 Windows 缺 **Apple Root CA**（gsa.apple.com 证书链的根）。
   - 把 Apple Root CA（SHA1 `611E5B662C593A08FF58D14AE22452D198DF6C60`）装进 `Cert:\CurrentUser\Root` 后 TLS 通过。
   - 之后 iTunes 点登录没反应（按钮变灰、窗口挂着）；官方 Store 版不可靠。
2. 卸 Store 版 iTunes → 装 apple.com 官网 iTunes 12.13.12.3（202,558,432 B，Apple 签名）。
   - `/quiet` 只装了 iTunes64.msi；`Apple Mobile Device Service` 不存在 → 从安装器 CAB 提 `AppleMobileDeviceSupport64.msi` 安装，服务 Running。
3. AltServer 1.8.7 能认到 iPhone，但登录 Apple ID 报
   `Your account information was entered incorrectly. (-20970)`。
   - **不是密码错**：GitHub `altstoreio/AltStore#1924`（Windows）、`#1922`（macOS）同报；`nab138/iloader#1648` 分析：Apple 2026-12-25 起要求 `X-Apple-Client-App-Name` / capp，AltServer 1.8.7 没带。
   - AltServer 还依赖 iCloud for Windows（登录后自己下载 161 MB 的 iCloudSetup.exe；本机下载卡住时设了 WinHTTP 代理）。
   - 反复失败后 Apple ID 被锁：`-20209 This Apple Account has been locked for security reasons.` → https://iforgot.apple.com 解锁。
4. 改用 **iloader 2.4.8**（release notes: `Fixed auth error -20970`）：
   - 下载 `iloader-windows-x64.msi`（9,711,616 B）→ `msiexec /i ... /qn /norestart` → 装到 `C:\Program Files\iloader\iloader.exe`。
   - `iloader-windows-x64.exe` NSIS 版写 `%LOCALAPPDATA%\iloader\iloader.exe` 报 `Error opening file for writing`（未解决，直接换 MSI）。
   - SmartScreen 拦未签名 exe（提示不在普通窗口枚举里）；用 .NET `ProcessStartInfo { UseShellExecute = false }` 启动成功。
5. iloader 登录：Apple 账户解锁后成功；2FA 是「受信任设备 2FA request sent」。
   - 设备选 USB；点「导入 IPA」→ 选 `sheren-dshgo-0.7.53.ipa`。
   - 日志：`Successfully logged in to Apple ID` → `Successfully obtained certificate` → `Registered app IDs` → `Acquired provisioning profile` → `App signed!` → `Transferring App...` → `Installing: 10%…94%` → `Status: "InstallComplete"`（约 4 分钟）。
   - 日志目录：`%APPDATA%\me.nabdev.iloader\logs\iloader.2026-12-29.log`。
6. iPhone 桌面出现「舍人AI」→ 设置 → 通用 → VPN 与设备管理 → 开发者 App → 信任 Apple ID → 隐私与安全性 → 开发者模式 → 打开 → 重启 → 打开 App 成功。

## 本机留下过、之后要记得恢复的设置

- `netsh winhttp set proxy 127.0.0.1:7897`（为了 AltServer 下载 iCloudSetup）→ 用完 `netsh winhttp reset proxy`。
- Clash「🍎 Apple」代理组临时从 DIRECT 切到 Singapore 01（为下载加速）→ 用完切回 DIRECT。

## 原始资料 / 参考

- 安装包：`sheren-ai/releases` → `dshgo-latest` → `sheren-dshgo-0.7.53.ipa`（164,659,711 B，sha256 `0f9e363857a8af62ef515ff738a3d6ff6dcfbb80fa05caab6011a9fce9c1bb1c`）。
- iloader：https://github.com/nab138/iloader/releases/tag/v2.4.8
- 讨论：https://github.com/altstoreio/AltStore/issues/1924 · https://github.com/altstoreio/AltStore/issues/1922 · https://github.com/nab138/iloader/issues/1648
