# Android 功能门控 / 三档裁剪速查（2027-01-01）

线上 Android 是 `external/third-party/dshgo-sheren`（`sheren-main`，0.7.62 / `889765581`）这一套 Flutter + DSH Go fork；`external/sheren/android` 是旧 Compose 壳，只留测试 / debug，不做裁剪基线。

完整盘点在 `sheren/docs/product/android-editions.md`（代码结构、功能清单、缺口、三档矩阵）。这里只留以后改门控时要先看的点。

## 现在的门控怎么工作

- 后台：`sheren-agent/app_features.go` 的 `appFeatureDefs` 只有 **13 个** id（all-features / whale-island / star-entry / community-groups / dsgo-account / companion / tavern / pets / community / plugins / projects / stats / code）。v4 是角色 → `permissions.{android,ios}` → 用户 roleId；接口 `/console/api/app/features?platform=android` 返回最终 `features[].online`。
- 客户端：`app/lib/state/app_features_state.dart` 拉最终显隐，缓存 key = `app_features_v3_<platform>_<sha256(cookie)[:24]>`；`appFeatureOnline(ref,id)` 全 app 12 个文件 26 处引用。
- 主要入口：`ui/shell/sessions_drawer.dart` · `ui/shell/quick_panel.dart` · `ui/settings/settings_screen.dart` · `ui/settings/search/settings_search_page.dart` · `ui/features/feature_catalog.dart` · `ui/features/all_features_page.dart` · `ui/sheren/sheren_drawer_entry.dart` · `ui/chat/chat_screen.dart` · `ui/account/account_widgets.dart` · `ui/providers/providers_page.dart` · `ui/community/community_page.dart` · `ui/settings/about_page.dart`。
- 「全部功能」目录 `ui/features/feature_catalog.dart` 有 **29 个静态入口** + 动态 plugin-panel / plugin-canvas。29 条里只有 `community` / `plugins` 会被自己的 id 单独检查；`all-features` 隐藏的是整页。想按档位关 skills / terminal / phone / remote / schedules / subagents / models 等，必须先补门控 id 并在目录 / 设置 / 搜索一起检查。
- 本地「精简模式」：`state/slim_mode_state.dart` 的 `SlimFeature` = companion / tavern / pets / whaleIsland / community，存在 SharedPreferences `slim_mode.hidden`；入口 `ui/onboarding/slim_step.dart` + `ui/settings/slim_mode_section.dart`；16 个文件 26 处用 `slimModeProvider`。它只是 B/C 用户的本地自选，不是三档。

## 做三档 / 加新门控的硬注意

1. **默认全开**：`AppFeatureFlags.isOnline(id) => online[id] ?? true`。首次没拉 / 没缓存 / 未知 id 都是可见；做三档要先改成「后台默认档 / 上次同会话缓存 / 未知默认关」，别让 A 档首屏闪全量。
2. **隐藏 ≠ 停能力**：`SherenPaymentListener` 在 AndroidManifest 是 `enabled="true"` 常开；关掉 `stats` 只藏抽屉入口，不停采集。要同时停 native 采集 / 前台服务 / 不再申请权限。可参考 `slim_mode_state.dart` 的 `_companionAway()`（停 companion residency）。同类风险：`CareListenService`、superbrain scheduler、phone 无障碍 / Shizuku。
3. **入口会漏水**：抽屉、快捷面板、设置、设置搜索、全部功能目录、深链、引导建议要一起查；只藏一处等于没关。
4. **超脑不在任何门控内**：`companion/superbrain_*` 7 文件 + `companion_page.dart` 的 `SuperbrainSheet`；不在 13 id、不在全部功能目录，只能本机开关 + 后台熔断。要放 C 档独占必须新增 id。
5. **排队中的功能缺口**：统计官方模板 / 自定义 HTML 模板（app 内零引用）；抖音 / 小红书 / 欧路实时采集未搬（只有旧 App 11 库一次性导入）；无账单文件导入 UI；项目页只有新建 / 对话 / 刷新。
6. **三档建议**：一套代码一个 APK、后台角色 `simple` / `lite` / `deep`；先按 C 做全量母版并补门控、硬关、安全默认，再裁 A/B；A 要有独立简单首屏。别为 A/B 切分支或复制 `app/lib`，旧 `external/sheren/android` 不要当基线。
