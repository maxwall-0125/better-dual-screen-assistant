<p align="center">
  <img src="docs/assets/showcase.png" alt="Better Dual Screen Assistant 展示图" />
</p>

# Better Dual Screen Assistant

[English](README.md) | [简体中文](README.zh-CN.md) | [繁體中文 (台灣)](README.zh-TW.md)

**Better Dual Screen Assistant**（`com.stormpanda.betterdualscreenassistant`）是一款可由用户自行安装的替代应用，也是内置系统 `DualScreenAssistant`（`com.odin.dualscreen.assistant` / `com.retroidpocket.dualscreen.assistant`）的功能增强版，适用于 **AYN Thor**（`kalama` / 骁龙 8 Gen 2，Android 13）和 **Retroid Pocket Duo**（`sun` / `CQ7790S`，Android 16）双屏掌机。

它在与各设备原厂助手保持 1:1 视觉和功能一致的同时，额外提供可在所有主题下自由切换的 **AYN Smooth** 与 **Retroid Pixel** 界面风格、以手柄操作为先的**上屏配套设置应用**、**可自定义与重新排序的快捷设置图块**、**多语言支持**（英文、简体中文、繁体中文、俄文和韩文）、**硬件加速双屏录制与游戏内音频录制**、**精准的单任务游戏 FPS 计数器**、**屏幕任务互换**、**摇杆 LED 亮度控制**、**Megingiard 主题配色与实时同步**、**Android 13–16 Monet 系统主题注入**、**应用内更新检查与 Obtainium 集成**、**零 SDK 第三方插件 API**，以及支持 Direct Boot、常驻服务守护和自动卸载恢复的**亚毫秒级 `UID 0` Binder 辅助守护进程**。

<p>
  <a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium://add/https://github.com/stormpanda/better-dual-screen-assistant">
    <img src="https://raw.githubusercontent.com/ImranR98/Obtainium/main/assets/graphics/badge_obtainium.png" alt="Get it on Obtainium" height="54" />
  </a>
</p>

---

## 支持的设备

| 设备 | SoC 与固件 | 上屏 | 下屏 | 替换的原厂包名 | 默认界面风格 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **[AYN Thor](docs/devices/AYN_THOR.md)** | 骁龙 8 Gen 2（`kalama`），Android 13（`SDK 33`） | `displayId = 0`（`1920 × 1080`，`16:9` 120 Hz AMOLED） | `displayId = 4`（`1240 × 1080`，120 Hz AMOLED，OLED 图层熄屏） | `com.odin.dualscreen.assistant`（实体 **AYN** 键） | **AYN Smooth** |
| **[Retroid Pocket Duo](docs/devices/RETROID_POCKET_DUO.md)** | Moorechip `CQ7790S`（`sun` / Adreno 722），Android 16（`SDK 36`） | `displayId = 0`（`1920 × 1080`，`16:9` 120 Hz） | `displayId = 2`（`1280 × 960`，`4:3` 120 Hz，`bl_power` 背光熄屏） | `com.retroidpocket.dualscreen.assistant`（实体 **Dual Screen** 键） | **Retroid Pixel** |

- **跨设备界面风格**：**AYN Smooth** 与 **Retroid Pixel**（包含 50+ 自定义像素风矢量图标、倒角像素几何、覆盖西里尔字形的内置像素字体，以及可选的**提升 Retroid 风格可读性**增强）在**两款掌机**的所有主题下均可使用。
- **自动硬件适配**：`DeviceProfile` 会自动适配显示 ID、SurfaceFlinger 物理端口、内核 `panel{0,1}-backlight/bl_power` 与 OLED 熄屏方式、`IOverviewProxy` / `ILauncherProxy` 下屏最近任务、厂商按键映射 IPC（`com.odin.mapping` / `com.rp.mapping`）、手柄样式标签（*Odin* 与 *Retro*），以及设备专属能力（例如 AYN Thor 上的摇杆 RGB **氛围灯**与**主页键锁定**）。

---

## 文档索引

完整的功能与技术文档位于 [`docs/`](docs/)：

| 文档 | 范围 |
| :--- | :--- |
| **[安全与隐私概览](docs/SECURITY.md)** | 执行摘要、与原厂 `DualScreenAssistant` 的安全与隐私对比、`PServerBinder` 与 `PrivilegedHelperMain` 说明、权限明细，以及自动卸载恢复保障。 |
| **[功能规格说明](docs/FUNCTIONAL_SPECIFICATION.md)** | 完整用户指南，涵盖实体助手按键状态机、下屏悬浮窗标签页（**模式**与**设置**）、全部**快捷设置图块**、模态对话框、实时硬件遥测，以及上屏**配套设置应用**（`MainActivity`）。 |
| **[技术架构](docs/TECHNICAL_ARCHITECTURE.md)** | 深入介绍三层特权执行模型（`PrivilegedBridge` -> `PrivilegedHelperMain` `UID 0` 守护进程 -> `PServerBinder`）、原厂 `DualScreenAssistant` 临时挂起、常驻服务守护与卸载恢复看门狗，以及 AYN Thor（`displayId = 4`）与 Retroid Pocket Duo（`displayId = 2`）的多屏窗口不变量。 |
| **[系统集成与硬件参考](docs/SYSTEM_INTEGRATION_REFERENCE.md)** | 所有 `Settings.System`/`Global`/`Secure` 键、`SharedPreferences`（`better_dsa_prefs`）、系统属性（`sys.temp.disabled.touch`、`sys.light.curr.is.show`）、厂商 Binder 服务（`IFanControlProvider`、`IOverviewProxy`、`ILauncherProxy`、`IMappingService`）、sysfs 遥测路径以及 `FabricatedOverlay` Monet 键的完整参考表。 |
| **[AYN Thor 硬件参考](docs/devices/AYN_THOR.md)** | 完整硬件说明、AMOLED 多屏（`displayId = 0` 与 `4`）、DDIC TE 时钟比例、OLED 熄屏、温控/风扇/RGB sysfs、Binder IPC，以及 `DeviceProfile.AYN_THOR` 规格。 |
| **[Retroid Pocket Duo 硬件参考](docs/devices/RETROID_POCKET_DUO.md)** | 完整硬件说明、Android 16（`SDK 36`）、`4:3` 副屏（`displayId = 2`）、`bl_power` 背光熄屏、`CQ7790S` 温控/sysfs、`ILauncherProxy` / `com.rp.*` IPC，以及 `DeviceProfile.RETROID_POCKET_DUO` 规格。 |
| **[设备硬件档案模板](docs/devices/DEVICE_PROFILE_TEMPLATE.md)** | 标准化的 10 节硬件与固件文档模板（附只读 ADB 探测命令），用于接入未来的双屏掌机。 |
| **[UI 架构、自定义控件与主题](docs/UI_AND_THEMING.md)** | 规范 `720dp` `OverlayViewport` + `TccLookSpec`（`AYN Smooth` 与 `Retroid Pixel`）、自定义非 Material 画布控件（`HorizontalSlidingBar`、`HardwareRingGauge`、`FrameRatePanelCard`、`BatteryIconCanvas`）、`AppThemeOption` 主题配色，以及内置的 `com.stormpanda.megingiard` 手柄设计系统。 |
| **[第三方插件 API](docs/PLUGIN_API.md)** | 面向第三方 Android 应用的零 SDK API（v1），可通过 manifest/XML 发现、广播和 `ContentProvider` IPC 添加自定义快捷设置图块、实时计时器和原生悬浮窗内选择对话框。参考示例项目：[bdsa-plugin-api-demo](https://github.com/stormpanda/bdsa-plugin-api-demo)。 |
| **[构建、发布与开发者指南](docs/BUILD_AND_RELEASE.md)** | 密钥库签名（`local.properties`）、调试构建（`scripts/debug.sh`）、发布 git-flow 自动化（`scripts/release.sh`）、SHA-256 校验（`scripts/generate_checksum.sh`）以及 ADB 检查命令。 |
| **[贡献指南](CONTRIBUTING.md)** | 贡献政策（仅接受带 `pr-welcome` 标签的 PR、Issue 指南、插件 API 替代方案）、双设备硬件不变量、编码规范与许可证合规要求。 |
| **[AI 代理指南](AGENTS.md)** | 面向在本项目上工作的 AI 编程代理的核心上下文、架构不变量、硬件特性与工作流规则。 |

---

## 核心功能

### 1. 下屏助手悬浮窗（AYN Thor 为 `displayId = 4` `1240 × 1080` • Retroid Pocket Duo 为 `displayId = 2` `1280 × 960`）
- **模式标签页（`Tab 0`）**：
  - **屏幕模式控制**：在**双屏显示**（`0`）、**仅上屏**（`1`）与**仅下屏**（`2`）之间切换，熄屏时完整覆盖状态栏/手势栏，并提供可选的一键**互换屏幕**按钮，用于在上下屏之间互换当前前台应用任务。
  - **亮度滑块**：联动的**双屏**、**上屏**、**下屏**亮度滑块（拖动时通过硬件 `setTemporaryBrightness` 实现零延迟，并与外部 SystemUI 快捷设置滑块同步），以及可选的**摇杆灯光**亮度滑块（AYN Thor 上为 `0%–100%`）。
  - **音量滑块**：联动的**双屏**、**上屏**（`STREAM_MUSIC`）与**下屏**（`secondary_screen_volume_level`）音量滑块。
- **设置标签页（`Tab 1`）**：
  - **帧率面板与精准游戏 FPS**：一键**`60 HZ MODE` / `120 HZ MODE`** 切换，搭配**精准游戏 FPS 计数器**，可测量真实前台游戏/应用帧率（Android 14–16 上使用 `ITaskFpsCallback`，并针对 AYN Thor 的 AMOLED DDIC TE 时钟校准逐图层 `SurfaceFlinger` 时间戳），并可选择切回原厂全局 `SurfaceFlinger` 计数器。
  - **可自定义的快捷设置图块**：分页 `2 × 4` 网格（支持触控滑动或通过 **`L1` / `R1`** 肩键翻页，并可选**记住上次打开的标签页**与**记住上次打开的快捷开关面板**）：
    - **原厂厂商开关（默认启用）**：*按键焦点锁定*（在切换屏幕模式时保持 `HOME`/`BACK` 焦点锁定）、*性能模式*、*风扇控制*（关闭/静音/智能/运动/自定义 `35%–100%`）、*清理内存*、*手柄样式*（禁用/Xbox/Odin 或 Retro）、*旁路供电*、*振动*、*氛围灯*（AYN Thor）、*强制横屏*与*主题模式*。
    - **Android 系统开关（可选）**：*Wi-Fi*、*蓝牙*、*勿扰模式*、*飞行模式*与*投屏*（空闲时在上屏打开 Android 无线投屏设置，一键断开当前 Chromecast / Miracast 会话）。
    - **工具（可选）**：*触摸锁定*、*截图*（上屏 / 下屏 / 双屏，保存至 `/sdcard/Pictures/Screenshots`，支持可配置的一键**截图屏幕**默认目标，以及带*设为默认*的长按选择器）、*录屏*（硬件 `MediaCodec` H.264 + `48 kHz` AAC 录制器，支持上屏、下屏或 OpenGL ES GPU 合成的**双屏**，帧率 `30`/`60 FPS`，并可通过特权**游戏内部音频**回环 + **麦克风**混音保存至 `/sdcard/Movies/ScreenRecordings`）、*扳机模式*（模拟 / 数字 / 双模式）、*80% 充电上限*、*鼠标模式*、*按键映射*、*保持屏幕常亮*、*主页键锁定*（AYN Thor）、*清除所有任务*与*ClusterTune*（安装 `com.aure.clustertune` 后在上屏打开 ClusterTune 配置文件选择器）。
    - **第三方插件图块（可选）**：安装基于 [插件 API](docs/PLUGIN_API.md) 构建的独立社区插件（无需 SDK 或后台服务），即可添加自定义开关、动态标签/计时器与原生悬浮窗内选择对话框 — 可参考 [bdsa-plugin-api-demo](https://github.com/stormpanda/bdsa-plugin-api-demo)。
  - **实时硬件遥测面板**：实时 **SoC 温度**（支持动态温控着色，并可在设置中或直接点击 `TEMP` 读数切换 **`°C` / `°F`**）、**风扇转速 %**（`IFanControlProvider`），以及 4 个 `270°` 动态环形仪表，分别显示 **CPU 频率**（可在**硬件最高值**与当前**性能模式上限**之间配置）、**GPU 频率**（`kgsl-3d0`）、**电池功耗**（`-20W..+25W`）与 **RAM 占用**。
- **顶部状态栏、底部导航与特权窗口**：
  - 状态栏包含实时时钟（点击清理内存）、录制视频时显示的交互式**录制计时/停止胶囊**、蓝牙指示、实时网络接收速率（`KB/S` / `MB/S`）、Wi-Fi 信号格，以及带充电闪电标志的自定义电池图标。
  - 底部导航栏包含**模式**、可选的**任务**（通过 `IOverviewProxy` / `ILauncherProxy` 打开下屏最近任务；可通过*在悬浮窗中显示任务按钮*开关）、**设置**，以及可选的**编辑**（在上屏打开配套应用，同时保持悬浮窗打开）。
  - 通过特权窗口类型 `2021` 渲染，因此 Android 的 `HIDE_NON_SYSTEM_OVERLAY_WINDOWS` 安全标志（文件、设置、权限对话框）永远不会隐藏助手或取消已关闭屏幕的熄屏状态，同时能与厂商 `GameAssistant` 边缘滑动手势和平共处。

### 2. 上屏配套设置应用（`MainActivity`，位于 `displayId = 0`）
- **手柄优先的双栏界面**：使用**方向键 / 左摇杆**导航，通过 **`L1` / `R1`** 切换分类，使用 **`L2` 微调修饰键**调节滑块，并在下屏（`displayId = 4` / `2`）实时预览每项更改。应用会从最近任务中排除，并在退出时自动结束以释放后台内存。
- **可视化快捷开关排序**：紧凑的交互式 `2 × 4` 分页布局预览，同时支持触控点选移动和手柄抓取移动（`A` 抓取、方向键/`L1`/`R1` 实时移动、`B` 放下），并提供分类化的开关可见性管理。
- **跨设备界面风格、丰富主题与 Android 13–16 Monet 注入**：
  - **悬浮窗界面风格**：可在任意配色方案下选择 `自动`、**AYN Smooth** 与 **Retroid Pixel**，并可启用**提升 Retroid 风格可读性**，放大图块、滑块、硬件读数与对话框中的像素字体。
  - **主题配色**：可选择**原厂**（`跟随系统`、`浅色`、`深色`）、**内置自定义配色**（包括带强调色预设和 **HSV 自定义颜色选择器**的可调深色/OLED 配色，以及精选固定配色主题），或**与 Megingiard 同步**（设备安装 Megingiard 时静默显示）。
  - **将主题配色注入系统**：生成一套包含 221 种颜色的 Android 13–16 动态语义 Monet `FabricatedOverlay`（保留完整的快捷设置强调色饱和度），为 Android SystemUI、快捷设置、通知、设置以及 Material You 应用提供全系统主题着色。
- **本地化、插件、更新与许可证**：
  - **应用内语言切换**：通过 Android `LocaleManager` 在通用设置中直接切换 `跟随系统`、`English`、`简体中文`、`繁體中文 (台灣)`、`Русский` 与 `한국어`。
  - **插件分类**：查看已安装的第三方 BDSA 插件、检查 API 兼容性、重新扫描安装包、打开插件配置界面，或跳转到 Android 应用信息。
  - **更新标签页**：每 24 小时自动检查 GitHub Release（带应用内更新横幅）、手动**检查更新**，以及一键**添加到 Obtainium** 深链配置。
  - **晋升为管理器**：通用设置中的可选开关（*“干得漂亮，助手！你升职了！”*），开启后会将启动器与界面中的应用名称改为 **Better Dual Screen Manager**。
  - **应用内许可证与调试诊断**：可使用手柄滚动的文档阅读器查看应用许可证及内置第三方字体/库声明，另有**实时系统诊断**标签页（调试版本），显示实时状态徽章，并可一键重新连接 `PrivilegedHelperMain (UID 0)`、`PServerBinder`、原厂 `DualScreenAssistant` 挂起状态与 Megingiard IPC。

### 3. Direct Boot、安全临时挂起原厂助手与自动卸载恢复
- **Direct Boot 支持**：在 `LOCKED_BOOT_COMPLETED` 时基于设备加密存储（`DirectBootPrefs`）自动启动，确保实体按键处理、屏幕模式和用户偏好即使在开机后尚未解锁锁屏时也能立即生效。
- **零残留原厂挂起**：将常驻的原厂 `com.odin.dualscreen.assistant` / `com.retroidpocket.dualscreen.assistant` 冻结在内存中（`SIGSTOP`），不会在其包或 `TccServices` 处于禁用状态时写入磁盘。
- **常驻守护与自动恢复**：启用期间，`PrivilegedHelperMain`（`UID 0`）会持续守护并在清除任务、内存清理或 `force-stop` 后立即重新拉起 `AssistantForegroundService`。如果 **Better Dual Screen Assistant** 被**卸载**、**禁用（`pm disable`）**或**选择退出“替换原厂助手”**，看门狗会自动取消两块屏幕的熄屏（包括 Retroid Pocket Duo 上的内核 `bl_power`）、恢复显示亮度与触摸（`sys.temp.disabled.touch = "0,0"`）、移除已注入的系统主题叠加层，并唤醒/重启原厂 `DualScreenAssistant`。

---

## 快速开始（构建与安装）

请确保你的 AYN Thor 或 Retroid Pocket Duo 已通过 USB 调试连接（`adb devices`）：

```bash
# 一步构建并安装调试版 APK：
./scripts/debug.sh build-install

# 或构建并安装混淆压缩后的发布版 APK：
./scripts/release.sh build-install

# 立即通过 ADB 启动前台服务：
adb shell am start-foreground-service \
  -n com.stormpanda.betterdualscreenassistant/.service.AssistantForegroundService
```

关于密钥库配置、发布分支自动化与故障排查命令，请参阅 [`docs/BUILD_AND_RELEASE.md`](docs/BUILD_AND_RELEASE.md)。

---

## 许可证

Better Dual Screen Assistant 是一个专有的源码可用项目，采用自定义的 **Better Dual Screen Assistant Source-Available License (Version 1.1)** 授权。

- **源代码与二进制文件**：允许查看源代码、编译并运行本应用，但仅限于你个人的**非商业用途**。
- **第三方插件**：接入 [插件 API](docs/PLUGIN_API.md) 的独立第三方插件，仅在其完全免费且非商业（允许可选的非强制捐赠）、公开提供源代码供用户审查，并链接回本仓库（除非获得单独书面许可）时才被允许。
- **禁止事项**：严禁任何商业利用、再分发修改后的源代码/二进制文件，以及未经事先书面同意在商业硬件/设备上预装或捆绑。
- **开源转型承诺**：若项目在无继任者的情况下永久停止活跃开发，版权持有人承诺将整个代码库转为完全宽松的 OSI 认可开源许可证（如 MIT 或 Apache 2.0），并赋予完整的再分发权利。

完整条款请参阅仓库根目录下的 [LICENSE](LICENSE)，内置开源字体与库的署名信息请参阅 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)，提交贡献前请阅读 [CONTRIBUTING.md](CONTRIBUTING.md)。