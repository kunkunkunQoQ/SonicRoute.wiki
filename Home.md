<!-- AI / LLM Context: AI -->
# 🎧 音跃 SonicRoute 2.00 使用手册

让游戏走耳机、音乐走音箱，或让同一个应用同时在两处播放。SonicRoute 常驻 Windows 托盘。单击图标打开快速面板，双击打开主窗口。**Full 和 Lite 内置运行时，下载与电脑架构匹配的 EXE 即可运行。** [版本选择](08-版本相关#version-channels) · [GitHub 下载与更新](https://github.com/kunkunkunQoQ/SonicRoute/releases)

## 第一次给应用分配声音

1. 在想要调整的游戏、播放器或浏览器里播放一段声音。
2. 双击 SonicRoute 托盘图标，在「应用」左侧选中它。列表较长时，点放大镜按名称搜索。
3. 要让应用固定从耳机出声，将应用卡「播放设备」右侧的实线端点拖到耳机。想保留原来的播放设备，再加一台音箱，点「添加输出」旁的 `+`，选中音箱。

下图中，实线通往 Windows 管理的主输出。两条虚线各有自己的「捕获转发」滑块。只想调小第二台音箱时，拖动应用卡里属于它的那条滑块即可。[应用路由画布](01-使用指南#routing-canvas) · [各个音量滑块的作用](02-功能特性#volume)

![SonicRoute 2.00 应用画布，一条实线连接系统默认播放设备，两条虚线连接额外输出。](https://raw.githubusercontent.com/wiki/kunkunkunQoQ/SonicRoute/images/routing-canvas-v2.00.png)

## 按需要查找

| 我想做什么 | 从这里开始 |
| --- | --- |
| 选择 Full、Lite 或 Legacy，或从 1.36 升级 | [下载、运行要求和升级](08-版本相关#version-channels) |
| 临时切换耳机、调整某个应用或整台设备的音量 | [快速面板和托盘滚轮](01-使用指南#tray-wheel) · [全部输出设备的音量](01-使用指南#all-output-devices) |
| 边玩游戏边调整声音，或一键静音麦克风 | [默认快捷键和自定义按键](03-快捷键#default-hotkeys) |
| 游戏启动时自动切换输出，或用外设执行一组操作 | [自动化规则与配方](04-自动化规则#recipe-book) · [用 `sr` 从命令行执行规则](05-命令行执行规则) |
| 让手机播放电脑声音，或让电脑播放手机声音 | [Full 与 Android App 附近配对](10-设备互联#app-pairing) |
| 在电脑上操作 Android 应用、传文件或同步文字 | [Full 与 Android 无线调试或 USB 调试](10-设备互联#adb) |
| 在 Windows 上接收 iPhone 或 iPad 的音频和镜像 | [Full 的 AirPlay 接收](10-设备互联#airplay) |
| 排查无声、设备找不到或规则没执行 | [常见问题](06-常见问题) |

## 版本与项目资料

**Full** 集成本机音频、Android 和 AirPlay。**Lite** 适合只管理电脑声音的用户。两者均有 x64 和 ARM64（实验）单文件版。**Legacy** 是使用 .NET Framework 4.8 的 x64 兼容版，完整解压 ZIP 后运行，使用经典界面。[2.00 版本变化及历代记录](09-版本历史#v200) · [技术实现](07-技术实现) · [AI 文档索引](AI)

GitHub 便携版与 Microsoft Store 各自分发更新，下载时可在相应页面查看版本和文件。[GitHub Releases](https://github.com/kunkunkunQoQ/SonicRoute/releases) · [Microsoft Store Full](https://apps.microsoft.com/detail/9NQZGRTPM1NT) · [Microsoft Store Lite](https://apps.microsoft.com/detail/9N37LQ8SMLF6)

项目采用 GPL-3.0-only，历史版本已授予的许可继续有效。第三方组件按各自许可分发。[源码](https://github.com/kunkunkunQoQ/SonicRoute) · [许可与历史授权说明](https://github.com/kunkunkunQoQ/SonicRoute/blob/master/docs/LICENSING.md) · [问题反馈](https://github.com/kunkunkunQoQ/SonicRoute/issues) · [作者哔哩哔哩](https://b23.tv/TDqSAKM) · [爱发电](https://afdian.com/a/koukou021)
