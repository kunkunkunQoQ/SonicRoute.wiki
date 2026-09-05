# 🎧 音跃 SonicRoute

Windows 10/11 **按应用音频快速切换**工具：一键切换**单个应用**的输出设备 / 音量 / 静音，**不改系统默认设备**。基于 EarTrumpet 已验证的 Windows Per-App Audio Routing 机制（`IAudioPolicyConfigFactory` / `SetPersistedDefaultAudioEndpoint`），不猜 API。

作者：[困困困](https://github.com/kunkunkunQoQ) ｜ 最新版本 **v1.11** ｜ Win10/11 x64 ｜ C# / .NET 8 / WPF

## 这是什么

玩游戏 / 直播 / 开会时，经常需要在**耳机、音箱、显示器、虚拟声卡**之间来回切换，系统音量合成器要一步步点。音跃让你：

- **一键**把「正在用的应用」（游戏、Chrome、Discord、QQ…）的输出切到任意设备
- **滚轮 / 快捷键**随时调当前应用音量、一键静音
- 单独给每个应用设置设备，**不影响其他应用、不改系统默认设备**
- 每个应用**记住自己的设备**（Windows 持久化，重启后依然生效）
- 输入设备（麦克风）同样支持按应用切换

## 系统要求

| 项目 | 要求 |
|---|---|
| 系统 | Windows 10 / 11（x64） |
| 运行时 | 绿色版内置；Lite 版需 [.NET 8 Desktop Runtime](https://dotnet.microsoft.com/zh-cn/download/dotnet/8.0) |
| 完整「一键还原」 | 建议 Win11 22H2+（Win10 部分功能受限） |

## 快速开始

1. **下载**（三选一）：
   - 🟢 **绿色免安装版**：解压即用，内置 .NET 运行时（~180MB）
   - ⚡ **轻量版 Lite**：体积小、内存低（~25MB），需 .NET 8
   - 🛍 **[微软商店版](https://apps.microsoft.com/detail/9NQZGRTPM1NT)**：自动更新
2. 运行后驻留**系统托盘**（右下角喇叭图标旁）
3. 三种基本操作：
   - **单击**托盘图标 → 快捷面板（切设备 / 音量 / 静音）
   - **双击**托盘图标 → 完整管理界面
   - 鼠标放到**系统托盘右侧任务栏**滚轮 → 调当前应用音量（OSD 提示）

## 页面导航

| 页面 | 内容 |
|---|---|
| [[功能特性]] | 全部功能详解（是什么 / 怎么用 / 注意） |
| [[使用指南]] | 从安装到进阶的分步教程 |
| [[快捷键]] | 完整快捷键表 + 自定义规则 |
| [[常见问题]] | 常见问题排查 |
| [[版本规范]] | 版本规则与发布信息 |
| [[更新日志]] | 最新版本更新内容 |
| [[技术实现]] | 底层实现原理 |

## 相关链接

- GitHub 仓库：[kunkunkunQoQ/SonicRoute](https://github.com/kunkunkunQoQ/SonicRoute)
- 微软商店：[音跃 SonicRoute](https://apps.microsoft.com/detail/9NQZGRTPM1NT)
- 作者主页：[困困困](https://github.com/kunkunkunQoQ) ｜ [哔哩哔哩](https://b23.tv/TDqSAKM) ｜ [爱发电](https://www.ifdian.net/a/koukou021)