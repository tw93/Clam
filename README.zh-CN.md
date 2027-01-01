# Clam 潮

[English](README.md) · 简体中文 · [Deutsch](README.de.md) · [Français](README.fr.md) · [Nederlands](README.nl.md)

> **Clam 官方问题反馈与使用指南仓库。**
> Clam 是一款闭源、一次买断的原生 Mac 应用，配套免费的 iPhone、iPad 与 Android 伴侣 App。本仓库仅用于沉淀官方文档、收集产品 Bug、功能建议与跟进处理进度，不包含应用源码。

**Clam** 是专为 Apple Silicon Mac 打造的原生轻量 Coding Agent 客户端：在一个 Swift 窗口里并行运行 **Claude**、**Codex**、**Grok Build**、**Cursor**、**Antigravity**、**DeepSeek Harness**、**GitHub Copilot**、**OpenCode** 与 **Pi**，由独立的 Rust 后台引擎 `clamd` 托管进程。关闭或更新 Clam 不会打断正在干活的 Agent，等你确认的会话自动置顶，出门也能在手机通知上直接审批命令、查看 Diff 与回复。

## 下载 Clam

| 平台 | 系统要求 | 下载地址 | 使用说明 |
| --- | --- | --- | --- |
| **Mac** | macOS 15 及以上，Apple Silicon | [clam.day](https://clam.day/zh/?utm_source=github.com&utm_medium=referral&utm_campaign=clam-readme) · [直接下载 DMG](https://clam.day/download?utm_source=github.com&utm_medium=referral&utm_campaign=clam-readme) · `brew install --cask tw93/tap/clam` | [帮助文档](https://clam.day/zh/help?utm_source=github.com&utm_medium=referral&utm_campaign=clam-readme) |
| **iPhone / iPad** | iOS / iPadOS 18 及以上，免费 | [App Store](https://apps.apple.com/app/id6841946043) | [手机端说明](https://clam.day/zh/#mobile?utm_source=github.com&utm_medium=referral&utm_campaign=clam-readme) |
| **Android** | Android 9 及以上，免费 | [直接下载 APK](https://clam.day/download/android?utm_source=github.com&utm_medium=referral&utm_campaign=clam-readme) · [Google Play 测试版](https://play.google.com/apps/testing/day.clam.mobile) | [手机端说明](https://clam.day/zh/#mobile?utm_source=github.com&utm_medium=referral&utm_campaign=clam-readme) |

由 [Tw93](https://github.com/tw93) 设计并维护。Clam 只启动你本机装好并登录好的原版官方 CLI，绝不读取、保存或转发你的 CLI 登录凭证，所有对话记录都存在本机 SQLite 里。

![Clam Mac、iPhone 与 Android 三端总览](https://clam.day/img/shots/devices-zh.webp)

## Clam 能做什么

| 能力 | 核心体验 |
| --- | --- |
| **九款 Agent 同屏并行** | 在一个窗口里按项目运行 Claude、Codex、Grok Build、Cursor、Antigravity、DeepSeek Harness、GitHub Copilot、OpenCode 和 Pi，并支持导入已有 CLI 历史会话。 |
| **待确认置顶与手机审批** | 卡在权限确认的会话自动顶到最前，卡片展示命令与行级 Diff；Mac 上一键放行，离开电脑也能直接在 iPhone / Android 通知上允许或回复。 |
| **额度用完换模型继续** | 某个 Agent 触发 5 小时或周额度上限时，一键换其他可用模型带上上下文与改动继续做，或通过命令行 `clam review <agent>` 请第二个 Agent 做只读 Code Review。 |
| **定时任务与后台监控** | 按小时、每天或每周自动发送定时提示词；输入框上方实时查看 Agent 后台命令日志，收起终端时顶栏小点提示你的 Shell 是否仍在运行。 |
| **多台 Mac 与 Linux 主机** | 通过 SSH 连接 Mac mini 或 Linux 服务器，按 `⌃⌘[` 与 `⌃⌘]` 双向切换，不在当前屏幕的主机有会话等你时照样通知。 |
| **实时 Diff 与 Worktree** | 右侧栏实时列出改过的文件与行级 Diff、未提交和未推送数量，支持独立 Git Worktree 并行开发互不干扰。 |
| **原生轻量** | SwiftUI + AppKit 界面搭配独立 Rust 引擎：15.6 MB 安装包、空载含 `clamd` 约 49 MB 内存（使用中会升高）、M2 Pro 上 0.4 秒出现首个窗口。 |

## 快速开始

1. 从 [clam.day](https://clam.day/zh/?utm_source=github.com&utm_medium=referral&utm_campaign=clam-readme) 下载 Mac 版，拖入**应用程序**并打开。
2. Clam 会自动识别你本机已装的 Agent CLI；还没装的可在 **设置 › Agent** 一键安装与登录，或在 **设置 › 模型服务** 接入自己的 API Key。
3. 免费试用 5 天，所有功能全开且无需注册账号。配对手机时，装好免费的手机伴侣 App，扫描 Mac 上 **设置 › 手机** 里的二维码即可。

[博客文章](https://clam.day/zh/blog?utm_source=github.com&utm_medium=referral&utm_campaign=clam-readme) · [更新日志](https://clam.day/zh/releases?utm_source=github.com&utm_medium=referral&utm_campaign=clam-readme) · [免费浏览器工具](https://clam.day/zh/tools?utm_source=github.com&utm_medium=referral&utm_campaign=clam-readme)

**免费浏览器工具**：[会话 JSONL 查看器](https://clam.day/zh/tools/session-jsonl-viewer?utm_source=github.com&utm_medium=referral&utm_campaign=clam-readme)、[MCP 配置转换器](https://clam.day/zh/tools/mcp-config-converter?utm_source=github.com&utm_medium=referral&utm_campaign=clam-readme)、[Agent 忽略规则生成器](https://clam.day/zh/tools/agent-ignore-generator?utm_source=github.com&utm_medium=referral&utm_campaign=clam-readme)、[敏感信息脱敏工具](https://clam.day/zh/tools/secret-redactor?utm_source=github.com&utm_medium=referral&utm_campaign=clam-readme)，全部纯本地运行不上传任何数据。

## 精选指南

- [Mac 上怎么选 Claude Code 图形界面：六款工具横向对比](https://clam.day/zh/blog/claude-code-gui-mac?utm_source=github.com&utm_medium=referral&utm_campaign=clam-readme)：原生客户端、Electron 套壳与终端方案怎么取舍。
- [怎么用手机控制 Claude Code：官方遥控、Codex、Happy 和 Clam](https://clam.day/zh/blog/claude-code-on-your-phone?utm_source=github.com&utm_medium=referral&utm_campaign=clam-readme)：离开工位如何继续审批与回复。
- [Claude 触发 5 小时限额怎么办：跨 Agent 交接与 Git Worktree 实战](https://clam.day/zh/blog/claude-rate-limit-agent-handoff?utm_source=github.com&utm_medium=referral&utm_campaign=clam-readme)：额度撞墙时不丢上下文继续干活。
- [用第三方客户端跑 Claude、Antigravity、Codex 会被封号吗](https://clam.day/zh/blog/coding-agent-ban-rules-terms?utm_source=github.com&utm_medium=referral&utm_campaign=clam-readme)：各家条款红线与凭据安全边界。
- [Mac 上怎么让 Claude Code 和 Codex 定时跑任务](https://clam.day/zh/blog/schedule-claude-codex-on-mac?utm_source=github.com&utm_medium=referral&utm_campaign=clam-readme)：定时提示词、权限策略与休眠机制。
- [Claude Code 上下文满了怎么办：什么时候 /compact，什么时候开新上下文](https://clam.day/zh/blog/claude-code-context-limit-fresh-session?utm_source=github.com&utm_medium=referral&utm_campaign=clam-readme)：零额外额度交接、溢出自动重试与过程折叠。
- [跨多台 Mac 和 Linux 服务器管理 Coding Agent：SSH 配对与单窗口切换](https://clam.day/zh/blog/manage-multiple-macs-ssh-coding-agents?utm_source=github.com&utm_medium=referral&utm_campaign=clam-readme)：一次 SSH 引导、指纹锁定 TLS 与 `⌃⌘[` / `⌃⌘]` 切主机。
- [Claude Code 和 Codex 的后台任务与子 Agent 在 Mac 上怎么管](https://clam.day/zh/blog/coding-agent-background-tasks-subagents-mac?utm_source=github.com&utm_medium=referral&utm_campaign=clam-readme)：实时后台日志、终端运行指示点与进程组清理。
- [AI 改完代码，提交前怎么审 Diff](https://clam.day/zh/blog/review-ai-code-changes-before-commit?utm_source=github.com&utm_medium=referral&utm_campaign=clam-readme)：实时改动清单与跨模型只读 Review。
- [局域网、Tailscale 还是加密中继：手机远程连 Mac Coding Agent 方案对比](https://clam.day/zh/blog/tailscale-vs-relay-remote-coding-agents?utm_source=github.com&utm_medium=referral&utm_campaign=clam-readme)：局域网直连与端到端加密中继原理。

## 问题反馈与交流

- [提交 Bug 反馈](https://github.com/tw93/Clam/issues/new?template=bug.yml)
- [提出功能建议](https://github.com/tw93/Clam/issues/new?template=feature_request.yml)
- [提问或参与讨论](https://github.com/tw93/Clam/discussions)

Issue 与讨论区均为公开内容。涉及购买、找回授权码、设备名额管理或 14 天退款请直接发邮件到 [hi@clam.day](mailto:hi@clam.day)；发现安全漏洞请走 [.github/SECURITY.md](.github/SECURITY.md) 私下反馈。

## 常见问题

### 有公开 GitHub 仓库是不是代表 Clam 开源？

不是。本仓库用于官方文档、更新讨论与公开 Issue 跟进，应用源码不公开；每一次买断购买都在持续支持 Mac、iPhone、iPad 与 Android 四端的打磨更新。

### Clam 怎么收费？

下载后免费试用 5 天，所有功能全开。1 月 30 日前享早鸟 8 折：2 台 Mac 一次买断 $15.20，3 台 Mac 一次买断 $23.20，原价分别为 $19 与 $29。无订阅、后续更新免费、手机伴侣 App 免费，购买后 14 天内发邮件到 [hi@clam.day](mailto:hi@clam.day) 可全额退款。

### 会不会导致 Claude、Codex 或 Antigravity 封号？

Clam 只调用你本机已安装并登录好的原版官方 CLI，不读取、保存、刷新或转发任何 CLI 登录凭证，不共享账号，也不在后台轮询额度。

### 数据存在哪里？

对话记录全部留在你本机 Mac 的 SQLite 里。局域网内手机通过证书指纹固定 TLS 直连 Mac，出门走端到端加密中继。完整联网清单见[隐私说明](https://clam.day/zh/privacy?utm_source=github.com&utm_medium=referral&utm_campaign=clam-readme)。

## Tw93 的其他产品

[Mole 鼹](https://mole.fit/zh/) · [Yado 宿](https://yado.house/zh/) · [Pake 殼](https://pake.run/zh) · [MiaoYan 語](https://miaoyan.app/zh/) · [Kaku 書](https://kaku.fun/zh)
