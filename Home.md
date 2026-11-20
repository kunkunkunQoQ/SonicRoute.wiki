<!-- AI / LLM Context: AI -->
# 🎧 音跃 SonicRoute

**把每个应用的声音，送到你想要的设备。**

SonicRoute 是常驻托盘的 Windows 音频工具。让音乐走音箱、游戏与通话走耳机，为每个应用分别指定播放与录音设备；通过全局快捷键、任务栏托盘区域滚轮和快速面板实现无感掌控。

常用操作可自由组合成 [自动化规则](04-自动化规则)，并通过 `sr "规则名称或ID"` 从终端、脚本或硬件旋钮即时调用（[命令行说明](05-命令行执行规则)）。

**当前正式版：[v1.33](https://github.com/kunkunkunQoQ/SonicRoute/releases/tag/v1.33)** · 2026-11-18 发布

**1.34 开发版**已支持同一电脑应用同时输出到多个设备，Full 还增加了 Android 文件收发。11 月 20 日的本地 Full 测试包进一步改进了 USB 转 Wi-Fi 重连。[正式版与开发版对照](08-版本相关#version-channels) · [多设备播放操作](01-使用指南#multi-output)

`Windows 10 2004+ / Windows 11` · `Full .NET 10（含手机与 AirPlay 集成）` / `Lite .NET 10` / `Legacy x64` / `ARM64（实验）` · 九种语言 · GPL-3.0-only（历史许可既有权利保留）

📥 [下载正式版](https://github.com/kunkunkunQoQ/SonicRoute/releases/latest) · Microsoft Store ([Full](https://apps.microsoft.com/detail/9NQZGRTPM1NT) / [Lite](https://apps.microsoft.com/detail/9N37LQ8SMLF6)) · [开始使用指南](01-使用指南) · [GitHub 源码](https://github.com/kunkunkunQoQ/SonicRoute)

> [!TIP]
> 使用 AI 助手排查问题时，可提供 [Wiki AI 索引](AI)。其中列出了版本归属、源码位置和排查入口。

---

## 🎯 我想实现什么？（场景速查直达）

<a href="01-使用指南" title="从使用指南开始"><img src="https://raw.githubusercontent.com/wiki/kunkunkunQoQ/SonicRoute/images/mascot/welcome-guide.png" width="68" align="right" alt="看板娘轻轻示意从使用指南开始"></a>

根据您的日常使用场景，直接跳转到对应教程与操作方法：

| 您的需求场景 | SonicRoute 做法 | 对应文档 |
|---|---|---|
| **游戏开黑，队友太吵或游戏声盖过语音** | 游戏独占耳机，语音软件走耳麦，音乐走音箱；单独滑动应用音量滑块调节，互不影响 | [应用独立分流教程](01-使用指南#scene-tutorials) |
| **全屏玩游戏免切屏盲调与换轨** | 鼠标悬停在托盘图标上普通滚轮调音量，Shift+滚轮调系统音量，Alt+滚轮切应用设备，Alt+Shift+滚轮切系统默认设备；开启「托盘区域滚轮」后可在整个通知区盲操 | [托盘滚轮盲操指南](01-使用指南#tray-wheel) |
| **接了多套音箱、耳机或显示器，想分别微调硬件音量** | 单击托盘呼出快速面板，点击展开箭头滑出全部输出设备面板，独立微调每个硬件端点的音量与静音 | [全部输出设备音量面板](01-使用指南#all-output-devices) |
| **临时离开电脑、拿外卖或私密通话** | 按下 `Ctrl+Shift+N` 一次切换 Windows 录音端点的静音状态，屏幕 OSD 浮窗一眼确认是否闭麦 | [全局静音与快捷键](03-快捷键#default-hotkeys) |
| **每次开游戏都要插拔耳机、改 Windows 设置** | 设定自动化规则：检测到游戏启动自动「切换耳机 + 设音量 40% + 启动语音」，退出自动切回音箱 | [自动化规则与配方库](04-自动化规则#recipe-book) |
| **使用 Stream Deck 旋钮或脚本联动音频** | 无需启动额外常驻服务，从终端、AutoHotkey 或硬件按键执行 `sr "规则名"` 调用已保存的规则 | [命令行与第三方联动](05-命令行执行规则) |
| **手机 / Apple 设备声音接入电脑，或在电脑上操作手机应用** | Full 版内置纯 C# Android 后端与自研 AirPlay 音画接收：支持 Android 扫码/配对码同卡配对与局域网 mDNS 已保存设备搜索、H.265/H.264 与声画解码器选择、独立虚拟屏/主屏镜像与前台门控手柄透传；同时支持局域网 AirPlay 音频/等比镜像并可转发至电脑或已连接 Android 扬声器/蓝牙 | [手机音频与虚拟屏指南](01-使用指南#phone-integration) |

---

## 💡 常见疑虑 3 秒速览

> [!TIP]
> **Q：关闭 SonicRoute 后，应用的分流与音量设置还会保留吗？**
> **A：会！** 应用音频路由由 Windows 系统音频引擎原生持久化保存；关闭 SonicRoute 后设置依然生效。仅快捷键、托盘滚轮和自动化规则需要软件在后台常驻运行。

> [!NOTE]
> **Q：启动提示缺少桌面运行库怎么办？**
> **A**：请根据下载包安装匹配架构的 [.NET 10 Desktop Runtime](https://dotnet.microsoft.com/zh-cn/download/dotnet/10.0)；Legacy x64 基于系统自带的 .NET Framework 4.8，免装任何外部运行库（历史 NET8 兼容版已停更，保留历史下载）。

> [!NOTE]
> **Q：软件在后台如何检测应用变化？**
> **A：** SonicRoute 优先响应 Windows 系统事件，并保留必要的每秒进程快照兜底；不需要的数据按需清理。实际资源占用会随设备和使用情况变化。

---

## 🧭 文档全景导航

| 模块分类 | 推荐阅读对象 | 包含文档 |
|---|---|---|
| **📖 入门与日常使用** | 新手用户、日常游戏玩家、办公人群 | • [01 · 快速上手与日常使用](01-使用指南)（安装选型、托盘操作、快速面板、音量与当前应用、手机音频与虚拟屏）<br>• [02 · 核心机制与路由规则](02-功能特性)（三档路由模型、事件驱动、音量层级、手机音频接管）<br>• [03 · 全局快捷键与无感盲操](03-快捷键)（默认按键表、键位录制、防冲突、盲操流） |
| **🤖 自动化与极客联动** | 进阶玩家、主播、外设玩家 | • [04 · 自动化规则与配方库](04-自动化规则)（6大触发、39种操作参数字典、8套实战场景配方）<br>• [05 · 命令行与第三方联动](05-命令行执行规则)（`sr` 短命令协议、AHK、Stream Deck 接入代码） |
| **🛠 排障与底层架构** | 故障排查、极客、开源贡献者 | • [06 · 常见问题与排障指南](06-常见问题)（运行库、无声、会话丢失等分类诊断决策树）<br>• [07 · 架构设计与技术实现](07-技术实现)（Core/WPF 分层架构、COM 互操作、进程快照机制） |
| **📌 版本与历史归档** | 软件升级、历史追溯 | • [08 · 版本选型与下载指南](08-版本相关)（Full/Lite/Legacy/Store 对照、自启机制）<br>• [09 · 版本历史与更新档案](09-版本历史)（自 v1.0.2 至今完整 Release 归档） |

---

## 🚀 1.33 主要变化

- 🍎 **自研 C# AirPlay 音频与屏幕镜像（仅 Full）**：支持局域网 PCM / ALAC / AAC-LC 与双声道无 SBR AAC-ELD 音频及 H.264 / 可选 H.265 等比镜像窗口（置顶 / `F11` 全屏、可选 4 位投屏码、曲名封面），快速面板支持切至电脑或已连接 Android 扬声器/蓝牙与拖拽流转（Apple 真机兼容性待实测验证）。
- 🎞️ **H.265 (HEVC) 与声画解码器选择（仅 Full）**：Android 设备页「声音」「画面」新增解码器选择（自动 / `Concentus Opus` / Windows D3D11 或软件解码 / `H.265`）与可见设备页按需编码器缓存查询（Android 端 HEVC 启动失败在同一连接自动回退 H.264，含关键帧恢复与损坏帧跳过）；游戏手柄仅在当前获焦前台 Android 窗口生效。
- 📱 **合并配对卡片、局域网 mDNS 搜索与配置恢复（仅 Full）**：左侧二维码（2 分钟自动换码、点击刷新）与右侧配对码/直接连接同卡不互阻；新增「搜索」按钮一次性 `_adb-tls-connect._tcp.local` 发现已保存无线设备；移除设备后保留可识别身份偏好，无线重连或 USB 显式恢复时自动还原。
- ⚡ **双麦克风 OSD 开关、配置保护与全端轻量优化（全版本）**：主题页独立提供「所有麦克风静音时 OSD 常驻」与「默认录音设备静音时 OSD 常驻」；实验设置合并单行「配置文件管理」卡片；>20 行应用启用 WPF 容器虚拟化，合并 OSD 过渡并释放已解码 PNG 原始字节与退役 GPU 视频纹理；Full 移除关窗显式 GC 与非阻塞 LOH 压实交由运行时自然回收；新增 `config.json.bak` 原子保护与按需错误诊断日志，并支持 Store Full（[`9NQZGRTPM1NT`](https://apps.microsoft.com/detail/9NQZGRTPM1NT)）与 Lite（[`9N37LQ8SMLF6`](https://apps.microsoft.com/detail/9N37LQ8SMLF6)）独立打包（`GPL-3.0-only`，支持在设置页离线查看）。

[查看 v1.33 完整更新日志](09-版本历史#-更新日志--v133-正式版-2026-11-18)

---

## 🔗 项目链接与许可

[GitHub 源码仓库](https://github.com/kunkunkunQoQ/SonicRoute) · [下载最新正式版](https://github.com/kunkunkunQoQ/SonicRoute/releases/latest) · Microsoft Store ([Full](https://apps.microsoft.com/detail/9NQZGRTPM1NT) / [Lite](https://apps.microsoft.com/detail/9N37LQ8SMLF6)) · [反馈建议与问题](https://github.com/kunkunkunQoQ/SonicRoute/issues) · [作者哔哩哔哩](https://b23.tv/TDqSAKM) · [爱发电赞助](https://afdian.com/a/koukou021)

**现行许可（2026-11-17 GPL 转换起）**：当前版本中版权所有者有权授权的完整 SonicRoute 项目（含此前代码）采用 [GNU GPL 第 3 版](https://github.com/kunkunkunQoQ/SonicRoute/blob/master/LICENSE)（仅该版本，`GPL-3.0-only`）。允许商用、销售与收费分发，须遵守 GPL；分发所涵盖的二进制文件时须按 GPL 第 6 条提供完整对应源码，所涵盖的修改作品须按 GPL 第 3 版分发并保留必要声明。

**历史版本与第三方组件**：此前已授予的 MIT 和旧自定义许可权限继续有效；本次修改不改写旧标签、已发布二进制文件或其附带许可，原始 `v1.32` 标签 `4e3138f` 的原始产物仍按 MIT 提供。第三方组件保留各自许可证。详见 [授权范围与转换说明](https://github.com/kunkunkunQoQ/SonicRoute/blob/master/docs/LICENSING.md)。

<div align="right"><sub><a href="AI" title="AI / LLM Context">🤖 AI Context</a></sub></div>
