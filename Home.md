# 🎧 音跃 SonicRoute · Windows 音频枢纽

Windows 10/11 **音频控制中心**：不止切换单个应用——**当前应用 / 全局应用 / 系统默认**三档音频路由、按应用音量与静音、设备管理中枢，一个托盘入口全盘掌控。基于 EarTrumpet 已验证的 Windows Per-App Audio Routing 机制（`IAudioPolicyConfigFactory` / `SetPersistedDefaultAudioEndpoint`），不猜 API。

作者：[困困困](https://github.com/kunkunkunQoQ) ｜ 最新版本 **v1.11** ｜ Win10/11 x64 ｜ C# / .NET 8 / WPF

## 音频枢纽，一个入口掌控全部

| 控制档位 | 作用 | 示例 |
|---|---|---|
| 🎯 **当前应用** | 只改正在用的那个应用 | 游戏走耳机，其他应用不动 |
| 🌍 **全局应用** | 所有运行中应用一起切 | 一键把所有应用切到虚拟声卡 |
| 🖥 **系统默认** | 改 Windows 系统默认设备 | 切换系统默认输出/输入 |
| ♻️ **一键还原** | 全部应用恢复默认 | 含已退出但设置过的应用 |

**配套枢纽能力**：
- **音量中枢**：按应用独立音量 / 静音，任务栏滚轮 + 快捷键 + 面板三通道
- **设备管理中枢**：输出/输入筛选、改名，耳机/音箱/显示器/虚拟声卡一目了然
- **麦克风枢纽**：按应用切输入设备 + 全局麦克风静音
- **快捷键中枢**：12 项动作全可自定义（键盘 F 区/单键/鼠标/滚轮）
- **当前应用自动检测**：跟随最近使用的前台应用，可单应用禁用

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