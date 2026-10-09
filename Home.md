# 🎧 音跃 SonicRoute

用托盘面板、快捷键、任务栏滚轮和自动化控制 Windows 每个应用的声音。

**当前正式版：[v1.21](https://github.com/kunkunkunQoQ/SonicRoute/releases/tag/v1.21)** · 2026-10-09 · Windows 10 2004+ / Windows 11 · Lite x64 / Legacy x64 / Lite ARM64（实验）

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
| 下载当前版本、查看 1.21 更新与发布状态 | [08 · 版本相关](08-版本相关) |
| 查阅旧版本变化与详细历史日志 | [09 · 版本历史](09-版本历史) |

## 1.21 主要变化

- 主题设置加入强调色编辑器；设备名称和输入设置采用统一布局，主界面及两个快速面板顶部显示英文名 SonicRoute。
- 自动化列表可搜索、筛选和排序；支持留空自动命名、复制执行命令、托盘收藏、音量档位、逐步失败后停止和执行另一条规则。
- 后台前台与麦克风状态改为事件优先；实验设置可即时启用原持续检查兜底，默认关闭。
- 新透明耳机图标；Lite、Legacy 功能检查各有 144 项断言通过。CPU 整体下降尚未得到证明。

Lite ARM64 仍为实验版，尚未完成真机完整验证。Microsoft Store 版本与功能以上架版本为准。

## 项目链接

[GitHub 源码](https://github.com/kunkunkunQoQ/SonicRoute) · [下载正式版](https://github.com/kunkunkunQoQ/SonicRoute/releases/latest) · [Microsoft Store](https://apps.microsoft.com/detail/9NQZGRTPM1NT) · [反馈问题](https://github.com/kunkunkunQoQ/SonicRoute/issues) · [作者哔哩哔哩](https://b23.tv/TDqSAKM) · [爱发电](https://www.ifdian.net/a/koukou021)

项目采用 [MIT License](https://github.com/kunkunkunQoQ/SonicRoute/blob/master/LICENSE)，分发时请保留版权与许可说明。
