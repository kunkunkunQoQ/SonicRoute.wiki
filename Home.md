# 🎧 音跃 SonicRoute

**把每个应用的声音，送到你想要的设备。**

SonicRoute 是常驻托盘的 Windows 音频工具。让音乐走音箱、游戏与通话走耳机，为应用分别选择播放与录音设备，再用快捷键、托盘区域滚轮和快速面板控制声音。

常用操作可以组合成 [自动化规则](04-自动化规则)，也能通过 `sr "规则名称或ID"` 从终端或脚本执行（[命令行说明](05-命令行执行规则)）。

**当前正式版：[v1.24](https://github.com/kunkunkunQoQ/SonicRoute/releases/tag/v1.24)** · 2026-10-20

Windows 10 2004+ / Windows 11 · Lite x64 / Legacy x64 / Lite ARM64（实验）

[下载正式版](https://github.com/kunkunkunQoQ/SonicRoute/releases/latest) · [Microsoft Store](https://apps.microsoft.com/detail/9NQZGRTPM1NT) · [开始使用](01-使用指南)

## 从这里开始

<a href="https://github.com/kunkunkunQoQ/SonicRoute/wiki/01-%E4%BD%BF%E7%94%A8%E6%8C%87%E5%8D%97" title="从使用指南开始"><img src="https://raw.githubusercontent.com/wiki/kunkunkunQoQ/SonicRoute/images/mascot/welcome-guide.png" width="68" align="right" alt="看板娘轻轻示意从左侧的入门步骤开始"></a>

1. [选择适合的版本](08-版本相关)，启动后双击托盘图标打开完整界面。
2. 在「设置 → 保留的设备」勾选常用输出与输入设备。
3. 单击托盘打开快速面板；在快捷面板中展开应用的设备栏，选择它要使用的设备。

常用设备用于快捷按钮和循环切换，完整设备下拉仍可选择其他可用设备。安装、输入功能与两种面板的操作见 [使用指南](01-使用指南)。

## 按需要找文档

| 想做什么 | 文档 |
|---|---|
| 安装、打开面板、调整设备与音量 | [01 · 使用指南](01-使用指南) |
| 了解当前应用、全局应用与系统默认的作用范围 | [02 · 功能特性](02-功能特性) |
| 查看默认按键、修改或清除绑定 | [03 · 快捷键](03-快捷键) |
| 设置触发条件，组合多个操作 | [04 · 自动化规则](04-自动化规则) |
| 从终端或脚本调用已保存的规则 | [05 · 命令行执行规则](05-命令行执行规则) |
| 排查运行库、设备、音量或命令问题 | [06 · 常见问题](06-常见问题) |
| 查看源码结构、音频接口与构建方法 | [07 · 技术实现](07-技术实现) |
| 下载、升级与了解当前变化 | [08 · 版本相关](08-版本相关) |
| 查阅旧版本更新记录 | [09 · 版本历史](09-版本历史) |

## 1.24 主要变化

- **自动化起步模板**：点「新建规则」旁的示例按钮，选择场景后直接进入编辑器；补齐应用和设备，保存后再启用。
- **最近执行详情**：实验设置中可选开启，默认关闭；可设存储上限，查看规则与每一步的状态和耗时。
- **应用图标与名称**：应用页可导入图标或恢复默认；没有可用图标时显示名称首字，配置备份可带上导入的图标。
- **读取与界面改进**：历史按需读取并取消过时请求，配置传输和图标处理复用现有后台路径；应用详情布局同步调整。

下载与当前更新说明见 [版本相关](08-版本相关)，旧版更新日志见 [版本历史](09-版本历史)。

## 项目链接

[GitHub 源码](https://github.com/kunkunkunQoQ/SonicRoute) · [下载正式版](https://github.com/kunkunkunQoQ/SonicRoute/releases/latest) · [Microsoft Store](https://apps.microsoft.com/detail/9NQZGRTPM1NT) · [反馈问题](https://github.com/kunkunkunQoQ/SonicRoute/issues) · [作者哔哩哔哩](https://b23.tv/TDqSAKM) · [爱发电](https://www.ifdian.net/a/koukou021)

项目采用 [MIT License](https://github.com/kunkunkunQoQ/SonicRoute/blob/master/LICENSE)，分发时请保留版权与许可说明。
