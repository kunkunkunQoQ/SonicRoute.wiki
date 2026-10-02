# 🎧 音跃 SonicRoute

用托盘面板、快捷键、任务栏滚轮和自动化控制 Windows 每个应用的声音。

**当前正式版：[v1.20](https://github.com/kunkunkunQoQ/SonicRoute/releases/tag/v1.20)** · Windows 10 2004+ / Windows 11 · Lite x64 / Legacy x64 / Lite ARM64（实验）

## 从这里开始

1. [选择版本并启动](01-使用指南#1-安装与首次启动)。
2. 在「设置 → 保留的设备」勾选常用设备，单击托盘打开快速面板。
3. [使用快捷键](03-快捷键)，或 [创建自动化规则](04-自动化规则) 完成重复操作。

## 按需要找文档

| 需要做什么 | 页面 |
|---|---|
| 安装、打开面板、调整音量和设备 | [01 · 使用指南](01-使用指南) |
| 了解有哪些功能及其作用范围 | [02 · 功能特性](02-功能特性) |
| 查看默认按键、修改或清除绑定 | [03 · 快捷键](03-快捷键) |
| 配置触发条件、操作步骤、复制及拖动排序 | [04 · 自动化规则](04-自动化规则) |
| 用 `sr "规则名称或ID"` 从终端或脚本执行规则 | [05 · 命令行执行规则](05-命令行执行规则) |
| 排查缺少运行库、应用不显示、声音活动或命令问题 | [06 · 常见问题](06-常见问题) |
| 了解源码结构、音频接口、性能机制与构建方法 | [07 · 技术实现](07-技术实现) |
| 下载当前版本、查看 1.20 更新与发布状态 | [08 · 版本相关](08-版本相关) |
| 查阅旧版本变化与详细历史日志 | [09 · 版本历史](09-版本历史) |

## 1.20 主要变化

- 简洁面板显示每应用实时声音活动，主题中可完全关闭；默认高度为 450px。
- OSD 可显示音量进度条，支持外观与位置调整，文字配色适应深浅主题。
- 自动化支持立即执行、规则/步骤复制、软件启动触发、明确静音、相对音量与全局麦克风控制。
- `sr` 短命令直接调用运行中的软件执行规则；改进面板、展开动画与步骤拖动。
- 优化后台轮询、缓存、界面复用、Legacy 切页和 OSD 更新流程。

ARM64 仍为实验版，尚未完成真机完整验证。Microsoft Store 的 1.20 x64 Lite 包已提交审核，商店版本以上架状态为准。

## 项目链接

[GitHub 源码](https://github.com/kunkunkunQoQ/SonicRoute) · [下载正式版](https://github.com/kunkunkunQoQ/SonicRoute/releases/latest) · [Microsoft Store](https://apps.microsoft.com/detail/9NQZGRTPM1NT) · [反馈问题](https://github.com/kunkunkunQoQ/SonicRoute/issues) · [作者哔哩哔哩](https://b23.tv/TDqSAKM) · [爱发电](https://www.ifdian.net/a/koukou021)

项目采用 [MIT License](https://github.com/kunkunkunQoQ/SonicRoute/blob/master/LICENSE)，分发时请保留版权与许可说明。
