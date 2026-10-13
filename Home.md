# 🎧 音跃 SonicRoute

<table>
<tr>
<td align="center" valign="middle" width="188"><img src="https://github.com/user-attachments/assets/de6fed82-12a4-4437-9cc1-117374607866" alt="音跃看板娘指向功能介绍和文档入口" width="164"></td>
<td valign="middle"><b>跟我把声音安排好吧。</b><br><br>为每个应用选择播放和录音设备，配合当前应用识别、快捷键、托盘滚轮和快捷面板调整设备与音量。<br><br>常用操作还可组合成 <a href="https://github.com/kunkunkunQoQ/SonicRoute/wiki/04-%E8%87%AA%E5%8A%A8%E5%8C%96%E8%A7%84%E5%88%99">自动化规则</a>，或用 <a href="https://github.com/kunkunkunQoQ/SonicRoute/wiki/05-%E5%91%BD%E4%BB%A4%E8%A1%8C%E6%89%A7%E8%A1%8C%E8%A7%84%E5%88%99"><code>sr "规则名称或ID"</code></a> 执行。<br><br><a href="https://github.com/kunkunkunQoQ/SonicRoute/wiki/01-%E4%BD%BF%E7%94%A8%E6%8C%87%E5%8D%97">开始使用 →</a> · <a href="https://github.com/kunkunkunQoQ/SonicRoute/wiki/02-%E5%8A%9F%E8%83%BD%E7%89%B9%E6%80%A7">功能说明 →</a> · <a href="https://github.com/kunkunkunQoQ/SonicRoute/wiki/06-%E5%B8%B8%E8%A7%81%E9%97%AE%E9%A2%98">遇到问题？</a></td>
</tr>
</table>

**当前正式版：[v1.22](https://github.com/kunkunkunQoQ/SonicRoute/releases/tag/v1.22)** · 2026-10-11 · Windows 10 2004+ / Windows 11 · Lite x64 / Legacy x64 / Lite ARM64（实验）

v1.22 修复复制执行命令卡顿与失败处理，并统一菜单排版。下载与更新说明见 [版本相关](08-版本相关)。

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
| 下载当前版本、查看 1.22 更新与发布状态 | [08 · 版本相关](08-版本相关) |
| 查阅旧版本变化与详细历史日志 | [09 · 版本历史](09-版本历史) |

## 1.22 主要变化

- 精简商店自启动接口；商店版与普通版开机自启分别控制，窗口激活互不混用。
- 自动化页面按需加载；托盘、自动化和音量预设菜单统一样式。
- 修复复制执行命令卡顿，并修正九种语言文案。

旧版更新日志见 [版本历史](09-版本历史)。

## 项目链接

[GitHub 源码](https://github.com/kunkunkunQoQ/SonicRoute) · [下载正式版](https://github.com/kunkunkunQoQ/SonicRoute/releases/latest) · [Microsoft Store](https://apps.microsoft.com/detail/9NQZGRTPM1NT) · [反馈问题](https://github.com/kunkunkunQoQ/SonicRoute/issues) · [作者哔哩哔哩](https://b23.tv/TDqSAKM) · [爱发电](https://www.ifdian.net/a/koukou021)

项目采用 [MIT License](https://github.com/kunkunkunQoQ/SonicRoute/blob/master/LICENSE)，分发时请保留版权与许可说明。
