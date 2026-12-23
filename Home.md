<!-- AI / LLM Context: AI -->
# 🎧 音跃 SonicRoute 2.11 使用手册

让游戏走耳机、音乐走音箱，或让同一个应用同时在两处播放。SonicRoute 常驻 Windows 托盘。单击图标打开快速面板，双击打开主窗口。**Full 和 Lite 内置运行时，下载与电脑架构匹配的 EXE 即可运行。** [2.11 更新说明及下载](https://github.com/kunkunkunQoQ/SonicRoute/releases/tag/v2.11) · [版本选择](08-版本相关#version-channels) · [GitHub 发行页](https://github.com/kunkunkunQoQ/SonicRoute/releases) · [开发公告（2026-12-06）](08-版本相关#dev-notice)

## 第一次给应用分配声音

1. 在想要调整的游戏、播放器或浏览器里播放一段声音。
2. 双击 SonicRoute 托盘图标，在「应用」左侧选中它。列表较长时，点放大镜按名称搜索。
3. 要让应用固定从耳机出声，将应用卡「播放设备」右侧的实线端点拖到耳机。想保留原来的播放设备，再加一台音箱，点「添加输出」旁的 `+`，选中音箱。

下图中，实线通往 Windows 管理的主输出。两条虚线各有自己的「捕获转发」滑块。只想调小第二台音箱，把它那一路的滑块调低即可。每路可保存音量、静音和上限，右键该路可将上限设为 1%–300%。[应用路由画布](01-使用指南#routing-canvas) · [转发音量设置](01-使用指南#forward-volume) · [各个音量滑块的作用](02-功能特性#volume)

![SonicRoute 2.00 应用画布，一条实线连接系统默认播放设备，两条虚线连接额外输出。](https://raw.githubusercontent.com/wiki/kunkunkunQoQ/SonicRoute/images/routing-canvas-v2.00.png)

也可以在快速面板里展开电脑应用的行。耳机继续作为主输出时，按住 `Ctrl` 单击音箱即可添加捕获转发，再按住 `Ctrl` 单击音箱即可取消。逐进程音频转发从 Windows 10 2004（内部版本 19041）起尝试，实际可用性取决于运行时能否启动捕获并返回 PCM 音频。要为本机应用选择麦克风，请在「设置 → 杂项」打开「麦克风选项」和「在快速面板显示麦克风」，再从应用展开行的「录音」中选择设备。[快速面板的播放和录音设置](01-使用指南#quick-panel-capture)

2.11 在 2.10 的**音频分组**、**输出音量联动**与**多输出同步窗口**基础上，扩展自动化至 **8 种触发 / 41 项动作**（Full 新增外部音源接入/断开），新增主窗口位置记忆、25 秒闲置释放图形资源与统一更新检查；Full 新增 Windows Link **盘符共享**、**「电脑全部声音」双端同播**、**Android 1.4** 联动与小米/BoringSSL ADB 配对修复。[音频分组](01-使用指南#audio-groups) · [音量联动](01-使用指南#volume-link) · [同步窗口](01-使用指南#sync-window) · [设备互联](10-设备互联)

## 按需要查找

| 我想做什么 | 从这里开始 |
| --- | --- |
| 选择 Full 或 Lite，或从 1.36 升级 | [下载、运行要求和升级](08-版本相关#version-channels) |
| 临时切换耳机、调整某个应用或整台设备的音量 | [快速面板和托盘滚轮](01-使用指南#tray-wheel) · [全部输出设备的音量](01-使用指南#all-output-devices) |
| 边玩游戏边调整声音，或一键静音麦克风 | [默认快捷键和自定义按键](03-快捷键#default-hotkeys) |
| 把多个应用归为一组，或联动多路输出音量 | [音频分组](01-使用指南#audio-groups) · [音量联动](01-使用指南#volume-link) · [多输出同步窗口](01-使用指南#sync-window) |
| 游戏启动时自动切换输出，或用外设执行一组操作 | [自动化规则与配方](04-自动化规则#recipe-book) · [用 `sr` 从命令行执行规则](05-命令行执行规则) |
| 让手机播放电脑声音，或让电脑播放手机声音 | [可选 Android App 附近配对](10-设备互联#app-pairing) · [免装 App 的 ADB 音频](10-设备互联#adb) |
| 不连电脑，直接在手机上为应用设置播放设备 | [SonicRoute Android App 独立分流](10-设备互联#app-pairing) |
| 在电脑上操作 Android 应用、传文件或同步文字 | [Full 与 Android 无线调试或 USB 调试（无需手机 App）](10-设备互联#adb) |
| 在 Windows 上接收 iPhone 或 iPad 的音频和镜像 | [Full 的 AirPlay 接收](10-设备互联#airplay) |
| 排查无声、设备找不到或规则没执行 | [常见问题](06-常见问题) |

## 版本与项目资料

**Full** 集成本机音频、Windows Link（局域网电脑互联、盘符共享及可选自建外网中继）、蓝牙 A2DP 接收、Android 1.4 联动和 AirPlay。**Lite** 适合只管理电脑声音的用户。两者均有 x64 和 ARM64（实验）单文件版，并支持音频分组、输出音量联动、多输出同步窗口、主窗口位置记忆、主题背景裁切和 v2 `.srconfig` 便携配置备份。[2.11 与历代版本记录](09-版本历史#v211) · [技术实现](07-技术实现) · [AI 文档索引](AI)

GitHub 便携版与 Microsoft Store 各自分发更新，下载时可在相应页面查看版本和文件。[GitHub 便携版下载页](https://github.com/kunkunkunQoQ/SonicRoute/releases) · [Microsoft Store Full](https://apps.microsoft.com/detail/9NQZGRTPM1NT) · [Microsoft Store Lite](https://apps.microsoft.com/detail/9N37LQ8SMLF6)

**SonicRoute Android App（可选，支持手机独立使用）**。与 Windows Full 互联**不强制安装手机端 App**——直接通过 USB 或无线调试（ADB）即可完成电脑与手机互联。安装 Android App（Android 10+）后，除可与 Full 在同一局域网或手机热点免调试配对外，也可不连电脑在手机上独立为应用设置播放设备或同时输出到第二台设备（切换第三方应用需 Shizuku 或 Root 权限）。**Android 1.4** 新增本机 Wi-Fi 热点发现（UDP `41077`）、共享请求横幅与可配置授权复用时长、可选整屏远程操控（`display.input`）、自适应视频 presets/恢复/耗时采样与可选前台纯文本剪贴板。[Android App 下载页](https://github.com/kunkunkunQoQ/SonicRoute-App/releases) · [安装说明](https://github.com/kunkunkunQoQ/SonicRoute-App/blob/main/README.md#install) · [Android 1.4 发布说明](https://github.com/kunkunkunQoQ/SonicRoute-App/releases/tag/v1.4)

项目采用 GPL-3.0-only，历史版本已授予的许可继续有效。第三方组件按各自许可分发。[源码](https://github.com/kunkunkunQoQ/SonicRoute) · [许可与历史授权说明](https://github.com/kunkunkunQoQ/SonicRoute/blob/master/docs/LICENSING.md) · [社区讨论](https://github.com/kunkunkunQoQ/SonicRoute/discussions) · [问题反馈](https://github.com/kunkunkunQoQ/SonicRoute/issues) · [作者哔哩哔哩](https://b23.tv/TDqSAKM) · [爱发电](https://afdian.com/a/koukou021)
