<!-- AI / LLM Context: AI -->
# 🎧 音跃 SonicRoute

**把每个应用的声音，送到你想要的设备。**

SonicRoute 是常驻托盘的 Windows 音频工具。让音乐走音箱、游戏与通话走耳机，为每个应用分别指定播放与录音设备；通过全局快捷键、任务栏托盘区域滚轮和双形态快速面板实现无感掌控。

常用操作可自由组合成 [自动化规则](04-自动化规则)，并通过 `sr "规则名称或ID"` 从终端、脚本或硬件旋钮即时调用（[命令行说明](05-命令行执行规则)）。

**当前正式版：[v1.26](https://github.com/kunkunkunQoQ/SonicRoute/releases/tag/v1.26)** · 2026-10-23 发布

`Windows 10 2004+ / Windows 11` · `Lite .NET 10` / `Lite NET8` / `Legacy x64` / `Lite ARM64（实验）` · 九种语言 · MIT 协议

📥 [下载正式版](https://github.com/kunkunkunQoQ/SonicRoute/releases/latest) · [Microsoft Store 商店页面（在架版本以页面为准）](https://apps.microsoft.com/detail/9NQZGRTPM1NT) · [开始使用指南](01-使用指南) · [GitHub 源码](https://github.com/kunkunkunQoQ/SonicRoute)

---

## 🎯 我想实现什么？（场景速查直达）

<a href="01-使用指南" title="从使用指南开始"><img src="https://raw.githubusercontent.com/wiki/kunkunkunQoQ/SonicRoute/images/mascot/welcome-guide.png" width="68" align="right" alt="看板娘轻轻示意从使用指南开始"></a>

根据您的日常使用场景，直接跳转到对应教程与操作方法：

| 您的需求场景 | SonicRoute 做法 | 对应文档 |
|---|---|---|
| **游戏开黑，队友太吵或游戏声盖过语音** | 游戏独占耳机，语音软件走耳麦，音乐走音箱；单独滑动应用音量滑块调节，互不影响 | [应用独立分流教程](01-使用指南#scene-tutorials) |
| **全屏玩游戏免切屏盲调声音** | 鼠标直接悬停在屏幕右下角任务栏托盘区域，滚动鼠标滚轮即可盲调当前游戏/音乐音量 | [托盘滚轮盲操指南](01-使用指南#tray-wheel) |
| **临时离开电脑、拿外卖或私密通话** | 按下 `Ctrl+Shift+N` 一键硬件级静音所有麦克风，屏幕 OSD 浮窗一眼确认是否闭麦 | [全局静音与快捷键](03-快捷键#default-hotkeys) |
| **每次开游戏都要插拔耳机、改 Windows 设置** | 设定自动化规则：检测到游戏启动自动「切换耳机 + 设音量 40% + 启动语音」，退出自动切回音箱 | [自动化规则与配方库](04-自动化规则#recipe-book) |
| **使用 Stream Deck 旋钮或脚本联动音频** | 无需启动额外常驻服务，从终端、AutoHotkey 或硬件按键执行 `sr "规则名"` 毫秒级联动 | [命令行与第三方联动](05-命令行执行规则) |

---

## 💡 常见疑虑 3 秒速览

> [!TIP]
> **Q：关闭 SonicRoute 后，应用的分流与音量设置还会保留吗？**
> **A：会！** 应用音频路由由 Windows 系统音频引擎原生持久化保存；关闭 SonicRoute 后设置依然生效。仅快捷键、托盘滚轮和自动化规则需要软件在后台常驻运行。

> [!NOTE]
> **Q：启动提示缺少桌面运行库怎么办？**
> **A**：请按下载包选择对应架构的 [.NET 10 Desktop Runtime](https://dotnet.microsoft.com/zh-cn/download/dotnet/10.0) 或 [.NET 8 Desktop Runtime](https://dotnet.microsoft.com/zh-cn/download/dotnet/8.0)。默认 Lite 使用 .NET 10，NET8 兼容版使用 .NET 8；Legacy x64 使用 .NET Framework 4.8。

> [!NOTE]
> **Q：软件在后台如何检测应用变化？**
> **A：** SonicRoute 优先响应 Windows 系统事件，并保留必要的每秒进程快照兜底；不需要的数据按需清理。实际资源占用会随设备和使用情况变化。

---

## 🧭 文档全景导航

| 模块分类 | 推荐阅读对象 | 包含文档 |
|---|---|---|
| **📖 入门与日常使用** | 新手用户、日常游戏玩家、办公人群 | • [01 · 快速上手与日常使用](01-使用指南)（安装选型、托盘操作、快速面板、音量与当前应用）<br>• [02 · 核心机制与路由规则](02-功能特性)（三档路由模型、事件驱动、音量层级）<br>• [03 · 全局快捷键与无感盲操](03-快捷键)（默认按键表、键位录制、防冲突、盲操流） |
| **🤖 自动化与极客联动** | 进阶玩家、主播、外设玩家 | • [04 · 自动化规则与场景配方库](04-自动化规则)（6大触发、37种操作参数字典、8套实战场景配方）<br>• [05 · 命令行与第三方联动](05-命令行执行规则)（`sr` 短命令协议、AHK、Stream Deck 接入代码） |
| **🛠 排障与底层架构** | 故障排查、极客、开源贡献者 | • [06 · 常见问题与排障指南](06-常见问题)（运行库、无声、会话丢失等分类诊断决策树）<br>• [07 · 架构设计与技术实现](07-技术实现)（Core/WPF 分层架构、COM 互操作、进程快照机制） |
| **📌 版本与历史归档** | 软件升级、历史追溯 | • [08 · 版本选型与下载指南](08-版本相关)（Lite/Legacy/Store 对照、自启机制）<br>• [09 · 版本历史与更新档案](09-版本历史)（自 v1.0.2 至今完整 Release 归档） |

---

## 🚀 1.26 主要变化

- **高权限应用图标**：修复部分应用在普通权限下无法读取进程路径时缺少图标的问题，并保留其他图标回退方式。
- **按需读取音频**：复用同一轮查询中的设备和策略对象，合并会话音量与静音读取；快速面板没有可见应用行时跳过对应查询。
- **静音与默认设备状态**：正确合并应用的多个播放会话静音状态，改善操作失败反馈，并区分播放/录音方向与设备角色。
- **.NET 10 与 Legacy 路径**：分别优化配置、规则持久化及程序路径复用，同时保留配置格式和迁移能力。
- **按需加载与关闭清理**：按界面需求读取图标元数据并复用缓存；修复退出时监听器锁等待问题，面板关闭后停止其专用刷新工作。

[查看 v1.26 完整更新日志](09-版本历史#-更新日志--v126-正式版-2026-10-23)

---

## 🔗 项目链接与许可

[GitHub 源码仓库](https://github.com/kunkunkunQoQ/SonicRoute) · [下载最新正式版](https://github.com/kunkunkunQoQ/SonicRoute/releases/latest) · [Microsoft Store](https://apps.microsoft.com/detail/9NQZGRTPM1NT) · [反馈建议与问题](https://github.com/kunkunkunQoQ/SonicRoute/issues) · [作者哔哩哔哩](https://b23.tv/TDqSAKM) · [爱发电赞助](https://www.ifdian.net/a/koukou021)

项目采用 [MIT License](https://github.com/kunkunkunQoQ/SonicRoute/blob/master/LICENSE) 开源协议，分发与修改请保留版权与许可声明。

<div align="right"><sub><a href="AI" title="AI / LLM Context">🤖 AI Context</a></sub></div>
