# Clam

English · [简体中文](README.zh-CN.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [Nederlands](README.nl.md)

> **Official feedback and issue tracker for Clam.**
> Clam is a closed-source, paid-once native Mac app with free iPhone, iPad, and Android companion apps. This repository is the official place to read guides, report bugs, suggest improvements, and follow progress. It does not contain the app's source code.

**Clam** is a native, light client for your coding agents on Apple Silicon Macs: run **Claude**, **Codex**, **Grok Build**, **Cursor**, **Antigravity**, **DeepSeek Harness**, **GitHub Copilot**, **OpenCode**, and **Pi** in one Swift window backed by a Rust background engine (`clamd`). Closing or updating Clam never interrupts a running agent, waiting sessions rise to the top, and you can inspect diffs, allow or deny permissions, and send replies right from your iPhone, iPad, or Android phone.

## Get Clam

| Platform | Requirements | Download | Guide |
| --- | --- | --- | --- |
| **Mac** | macOS 15 or later, Apple Silicon | [clam.day](https://clam.day/?utm_source=github.com&utm_medium=referral&utm_campaign=clam-readme) · [Direct DMG](https://clam.day/download?utm_source=github.com&utm_medium=referral&utm_campaign=clam-readme) · `brew install --cask tw93/tap/clam` | [Help](https://clam.day/help?utm_source=github.com&utm_medium=referral&utm_campaign=clam-readme) |
| **iPhone & iPad** | iOS / iPadOS 18 or later, free | [App Store](https://apps.apple.com/app/id6841946043) | [Mobile guide](https://clam.day/#mobile?utm_source=github.com&utm_medium=referral&utm_campaign=clam-readme) |
| **Android** | Android 9 or later, free | [Direct APK](https://clam.day/download/android?utm_source=github.com&utm_medium=referral&utm_campaign=clam-readme) · [Google Play beta](https://play.google.com/apps/testing/day.clam.mobile) | [Mobile guide](https://clam.day/#mobile?utm_source=github.com&utm_medium=referral&utm_campaign=clam-readme) |

Created and maintained by [Tw93](https://github.com/tw93). Clam runs the official CLIs you already installed and signed in to on your Mac, never reads, stores, or forwards your CLI login credentials, and keeps your conversations in local SQLite.

![Clam across Mac, iPhone, and Android](https://clam.day/img/shots/devices-en.webp)

## What Clam does

| Area | Highlights |
| --- | --- |
| **Nine agents, one window** | Run Claude, Codex, Grok Build, Cursor, Antigravity, DeepSeek Harness, GitHub Copilot, OpenCode, and Pi side by side by project, or import earlier CLI sessions without modifying their original files. |
| **Approvals first** | Sessions waiting for permission rise to the top with inline command and diff cards. Approve or deny with one click on Mac or straight from iPhone and Android notifications. |
| **Switch model and continue** | When an agent hits its 5-hour or weekly quota, hand the session off to another available model with its conversation and project changes intact, or run a read-only second-opinion review via `clam review <agent>`. |
| **Automations & background work** | Schedule hourly, daily, or weekly prompts in dedicated sessions, watch live agent background logs above the composer, and see a quiet terminal dot when your own shell has a running process. |
| **Several Macs & Linux hosts** | Connect secondary Macs or Linux servers over SSH, switch hosts with `⌃⌘[` and `⌃⌘]`, and receive waiting notifications from machines you are not currently viewing. |
| **Changes & worktrees** | Inspect every changed file with line-level diffs, uncommitted and unpushed counts at a glance, and isolated Git worktrees for parallel work. |
| **Native & light** | SwiftUI and AppKit frontend plus a Rust daemon (`clamd`): 15.6 MB DMG download, about 49 MB idle memory including `clamd` before any projects or sessions (more in use), and 0.4s to the first window on an M2 Pro. |

## Quick start

1. Download Clam for Mac from [clam.day](https://clam.day/?utm_source=github.com&utm_medium=referral&utm_campaign=clam-readme), drag it into **Applications**, and open it.
2. Clam detects the coding agent CLIs installed on your Mac. Install or sign in to any missing agent from **Settings › Agent**, or add an API key under **Settings › Model Services**.
3. Try every feature free for 5 days, with no account sign-up required. To connect your phone, install the free companion app and scan the QR code under **Settings › Phone**.

[Blog](https://clam.day/blog?utm_source=github.com&utm_medium=referral&utm_campaign=clam-readme) · [Release notes](https://clam.day/releases?utm_source=github.com&utm_medium=referral&utm_campaign=clam-readme) · [Free browser tools](https://clam.day/tools?utm_source=github.com&utm_medium=referral&utm_campaign=clam-readme)

**Free browser tools**: [Session JSONL Viewer](https://clam.day/tools/session-jsonl-viewer?utm_source=github.com&utm_medium=referral&utm_campaign=clam-readme), [MCP Config Converter](https://clam.day/tools/mcp-config-converter?utm_source=github.com&utm_medium=referral&utm_campaign=clam-readme), [Agent Ignore Generator](https://clam.day/tools/agent-ignore-generator?utm_source=github.com&utm_medium=referral&utm_campaign=clam-readme), and [Secret Redactor](https://clam.day/tools/secret-redactor?utm_source=github.com&utm_medium=referral&utm_campaign=clam-readme). All run locally in your browser.

## Selected guides

- [Claude Code GUI for Mac: Six Apps Compared](https://clam.day/blog/claude-code-gui-mac?utm_source=github.com&utm_medium=referral&utm_campaign=clam-readme): how native clients, Electron wrappers, and terminal setups compare.
- [Use Claude Code from Your Phone: Remote Control, Codex, Happy and Clam](https://clam.day/blog/claude-code-on-your-phone?utm_source=github.com&utm_medium=referral&utm_campaign=clam-readme): approving edits and replying away from your desk.
- [What to Do When Claude Hits Its 5-Hour Limit](https://clam.day/blog/claude-rate-limit-agent-handoff?utm_source=github.com&utm_medium=referral&utm_campaign=clam-readme): cross-agent handoff and Git worktrees in practice.
- [Will Third-Party Clients Get Your Claude, Antigravity, or Codex Account Banned?](https://clam.day/blog/coding-agent-ban-rules-terms?utm_source=github.com&utm_medium=referral&utm_campaign=clam-readme): vendor terms, official CLI boundaries, and credential hygiene.
- [How to Schedule Claude Code and Codex on Mac](https://clam.day/blog/schedule-claude-codex-on-mac?utm_source=github.com&utm_medium=referral&utm_campaign=clam-readme): recurring prompts, permissions, and sleep behavior.
- [Claude Code Context Limit: When to /compact and When to Start a Fresh Context](https://clam.day/blog/claude-code-context-limit-fresh-session?utm_source=github.com&utm_medium=referral&utm_campaign=clam-readme): zero-token handoffs, automatic overflow recovery, and folded execution steps.
- [Manage Coding Agents Across Multiple Macs and Linux Servers Over SSH](https://clam.day/blog/manage-multiple-macs-ssh-coding-agents?utm_source=github.com&utm_medium=referral&utm_campaign=clam-readme): one-time SSH setup, pinned TLS, and switching hosts with `⌃⌘[` / `⌃⌘]`.
- [Background Tasks and Subagents in Claude Code and Codex on Mac](https://clam.day/blog/coding-agent-background-tasks-subagents-mac?utm_source=github.com&utm_medium=referral&utm_campaign=clam-readme): live background logs, collapsed terminal dots, and process-group cleanup.
- [How to Review AI Code Changes Before You Commit](https://clam.day/blog/review-ai-code-changes-before-commit?utm_source=github.com&utm_medium=referral&utm_campaign=clam-readme): live diffs, unpushed counts, and second-opinion reviews.
- [LAN, Tailscale, or Encrypted Relay: How Your Phone Connects to Mac Coding Agents](https://clam.day/blog/tailscale-vs-relay-remote-coding-agents?utm_source=github.com&utm_medium=referral&utm_campaign=clam-readme): direct local links vs end-to-end encrypted relays.

## Feedback

- [Report a bug](https://github.com/tw93/Clam/issues/new?template=bug.yml)
- [Suggest a feature](https://github.com/tw93/Clam/issues/new?template=feature_request.yml)
- [Ask a question or join a discussion](https://github.com/tw93/Clam/discussions)

Issues and discussions are public. For purchase, license key, seat management, or 14-day refund questions, email [hi@clam.day](mailto:hi@clam.day). Send security reports privately through [.github/SECURITY.md](.github/SECURITY.md).

## FAQ

### Is Clam open source?

No. This repository hosts official guides, release discussions, and public issue tracking. The app's source code is private, and every purchase funds ongoing development across Mac, iPhone, iPad, and Android.

### How much does Clam cost?

Clam includes a 5-day full free trial. Through Jan 30, early-bird pricing is 20% off: $15.20 once for 2 Macs or $23.20 once for 3 Macs, regularly $19 and $29. No subscription, free updates, free iPhone/iPad/Android companion apps, and a 14-day full refund by emailing [hi@clam.day](mailto:hi@clam.day).

### Could Clam get my Claude, Codex, or Antigravity account banned?

Clam launches the unmodified official CLI you installed and signed in to on your Mac. It never reads, stores, refreshes, or proxies CLI login credentials, never shares accounts, and never polls usage in the background.

### Where is my data stored?

Conversations stay in local SQLite on your Mac. On the same network, paired phones connect directly to your Mac over pinned TLS; away from home, traffic passes through Clam's relay end-to-end encrypted. See the [privacy notes](https://clam.day/privacy?utm_source=github.com&utm_medium=referral&utm_campaign=clam-readme) for the complete network list.

## More apps by Tw93

[Mole](https://mole.fit) · [Yado](https://yado.house) · [Pake](https://pake.run) · [MiaoYan](https://miaoyan.app) · [Kaku](https://kaku.fun)
