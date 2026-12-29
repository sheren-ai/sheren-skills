---
name: sheren-ios
description: "舍人（Sheren）iOS 安装包侧载：Windows 上用 iloader 给 iPhone 装 sheren-dshgo-<version>.ipa，覆盖 Apple ID 登录 -20970 / -20209、iTunes / Apple Mobile Device 依赖、信任开发者证书与开发者模式。用于用户说「舍人 iOS 包怎么装」「AltServer 登录不上」「帮我装舍人 IPA 到 iPhone」等。"
---

# 舍人 iOS 包侧载（Windows · iloader）

2026-12-29 实测：Windows 11 TXZ + iPhone 16.7.16（国行），用 iloader 2.4.8 安装舍人AI 0.7.53（`sheren-dshgo-0.7.53.ipa`，bundle `io.github.ccch1mneyyy.dshgo`，最低 iOS 15.0，未签名）成功。

## 结论先看

- 用 **iloader 2.4.8**，不要用 AltServer 1.8.7 装 AltStore。Apple 2026-12-25 起改了认证，AltServer 1.8.7 的 `-20970` 是它没带 `X-Apple-Client-App-Name` 造成的，**和密码无关**；官方 AltSign PR #68/#69 截止 2026-12-29 仍未合并。
- 反复试错会把 Apple ID 锁了（`-20209`）→ 去 https://iforgot.apple.com 解锁；不要连续重试。
- 免费 Apple ID 签名 7 天过期（最多 3 个自签 App），到期再用 iloader 重签 / 重装。

## 1. 拿 IPA

- GitHub Release：`sheren-ai/releases` 的 `dshgo-latest`，资产 `sheren-dshgo-<version>.ipa`（当前只有舍人AI / DSH Go 的 iOS 包，没有单独的普通舍人 iOS）。
- 校验：与 `altstore.json` 的 `size` / `sha256` 对照（例 0.7.53：164,659,711 B，sha256 `0f9e363857a8af62ef515ff738a3d6ff6dcfbb80fa05caab6011a9fce9c1bb1c`）。
- 未签名 IPA 不能直接点开安装，必须用 iloader / AltStore 这类工具用自己的 Apple ID 签名。

## 2. Windows 准备

- **iTunes**：用 apple.com 官网版（`https://www.apple.com/itunes/download/win64`，12.13.12.3，Apple 签名），不要 Microsoft Store 版。
  - 官网安装器 `/quiet` 可能只装 `iTunes64.msi`，**没装 Apple Mobile Device Support** → 检查 `Get-Service 'Apple Mobile Device Service'` 是否 Running；没有就从安装包 CAB 提取 `AppleMobileDeviceSupport64.msi` 安装（`expand.exe -F:*`）。
  - 验证：`Get-PnpDevice` 有 `USB\VID_05AC...`，`Apple Mobile Device Service` Running。
- iloader 官方只要求 iTunes（usbmuxd）；iCloud / Apple Application Support / Bonjour 是 AltServer 路线的依赖，iloader 路线不需要。
- iPhone 用**数据线**直连（别走 HUB），解锁，点「信任此电脑」。

## 3. 装 iloader 2.4.8

- 官方 repo：https://github.com/nab138/iloader/releases/tag/v2.4.8 ；Windows 资产 `iloader-windows-x64.msi`（**不要只下 exe**）。
- 本机 TXZ 实测：`iloader-windows-x64.exe`（NSIS）装到 `%LOCALAPPDATA%\iloader\iloader.exe` 报 `Error opening file for writing`，换 **MSI** 装到 `C:\Program Files\iloader\iloader.exe` 成功。

  ```powershell
  msiexec /i iloader-windows-x64.msi /qn /norestart
  ```

- 启动时 SmartScreen 会拦未签名 exe；本机用 .NET `ProcessStartInfo { UseShellExecute = false }` 直接起可绕开（否则 `Start-Process` 可能卡在不可见的提示上），或让用户点「更多信息 → 仍要运行」。
- iloader 2.4.8 release notes：`Fixed auth error -20970`。

## 4. 用 iloader 装 IPA

1. 打开 iloader → ACCOUNT 填 Apple ID 邮箱 + 密码 → Login → 2FA（受信任设备弹窗 / 验证码）。
   - 成功 UI：显示当前登录账户；日志 `Successfully logged in to Apple ID`。
2. DEVICES 里选 `"<iPhone 名>" 的 iPhone USB`（不要选 Network，除非 USB 不行）；确认 iOS 版本。
3. 点 **导入 IPA** → 文件框填本地 `sheren-dshgo-<version>.ipa` 路径 → 打开。
4. 等它完成：注册设备 → 新证书 → App ID → 描述文件 → `App signed!` → `Transferring App...` → `Installing: 10% … 94%` → `Status: "InstallComplete"`，UI 显示「操作完成」。
   - 日志：`%APPDATA%\me.nabdev.iloader\logs\iloader.YYYY-MM-DD.log`。
   - 0.7.53 实测约 4 分钟（每 10% 约 20s）。
5. iPhone：桌面出现「舍人AI」→ **设置 → 通用 → VPN 与设备管理 → 开发者 App → 点 Apple ID → 信任**；再 **设置 → 隐私与安全性 → 开发者模式 → 打开 → 重启**（iOS 16+）。
6. 打开「舍人AI」。

## 常见错误

- `-20970 Your account information was entered incorrectly.`：不是密码错。换 iloader 2.4.8；别重试、别改密码。AltStore #1924 / #1922；分析 iloader #1648。
- `-20209 This Apple Account has been locked for security reasons.`：多次失败后 Apple 锁号。去 https://iforgot.apple.com 解锁（需验证码）；解锁后等几分钟再登。
- `-29004`：anisette 身份被拒；iloader 2.4.7/2.4.8 已修部分；可点「重置 Anisette 状态」/ 换 anisette 服务器。
- AltServer 卡在下载 `iCloudSetup`（161 MB）：AltServer 还依赖 iCloud for Windows；WinHTTP 默认不走系统代理 → `netsh winhttp set proxy 127.0.0.1:7897`（完事 `netsh winhttp reset proxy`）。不过直接换 iloader 路线更省事。
- 装完打不开 / 提示未受信任：信任开发者证书 + 开发者模式（第 4 节第 5 步）。
- 桌面找不到图标：在 App 资源库搜「舍人AI」。

## 相关

- 源：`https://github.com/sheren-ai/releases/releases/download/dshgo-latest/altstore.json`（AltStore / SideStore 源，兼容；但 Windows AltStore Classic 因 AltServer 1.8.7 的 `-20970` 当前走不通）。
- 工具：https://iloader.app · https://github.com/nab138/iloader
- 问题：altstoreio/AltStore#1924（Windows）、#1922（macOS）、nab138/iloader#1648（分析）。
- 本机 2026-12-29 完整时间线：`references/windows-txz-2026-12-29.md`
