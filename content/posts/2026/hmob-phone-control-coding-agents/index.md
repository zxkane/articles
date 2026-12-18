---
title: "Control Claude Code, Codex, Kiro, and agy from Your Phone"
description: "Hmob is a free iPhone, iPad, and Android app that answers and starts Claude Code, Codex, Kiro CLI, and agy agents running in herdr on your own host."
date: 2026-12-18
lastmod: 2026-12-18
draft: false
thumbnail: ./images/cover.png
usePageBundles: true
featured: true
codeMaxLines: 70
codeLineNumbers: true
toc: true
categories:
- AI Development
- Developer Tools
isCJKLanguage: false
tags:
- Hmob
- Herdr
- Coding Agents
- Claude Code
- Codex
- Kiro
- Antigravity
- iOS
- Android
keywords:
- control Claude Code from phone
- Codex CLI from iPhone
- Kiro CLI mobile
- Antigravity CLI agy remote
- coding agent approvals on Android
- herdr mobile client
---

A typical day of agentic coding no longer means one agent. Claude Code refactors one repository, Codex reviews a pull request in another, Kiro CLI works through a spec, and agy (the Antigravity CLI) tries a second approach in a scratch branch. Each one stops now and then for a permission prompt, a question, or the next instruction, and each one finishes at a moment you do not choose.

Vendor remote-control features cover only the vendor's own agent. A plain SSH terminal app reaches every agent, but leaves you to find which pane is waiting. [**Hmob**][hmob-site] is a free app for iPhone, iPad, and Android that shows which of your agents need you and lets you reply in their own terminals. The agents keep running in [herdr][herdr-site] on your Mac, Linux, or Windows host.

![Hmob shows Claude Code, Codex, Kiro, and agy status on a phone][cover]

> Checked on December 18, 2026 against the [Hmob install guides][hmob-install] and [release notes][hmob-changelog] (gateway `hmob` **1.9.0**) and the [herdr agents guide][herdr-agents] (`herdr` **0.9.5**). Hmob is an independent project and is not affiliated with herdr. This post replaces my earlier [Hmob for Herdr][hmob-herdr-post] post, which covered the first iOS-only release.

## Why one app works across Claude Code, Codex, Kiro, and agy

herdr is a terminal workspace manager for coding agents. It runs each agent in a pane and gives every supported agent the same states: `working`, `blocked` (waiting for you), and `idle`, with a finished agent shown as done until you look at it. Hmob opens any herdr pane as a terminal and shows the state herdr reports, so one inbox and one terminal view serve all four agents. On top of that, Hmob adds agent-specific parts: slash-command suggestions and notification switches per kind of agent.

herdr gets the state in one of two ways:

| Agent | How herdr gets its state |
| --- | --- |
| Claude Code | Reads the pane screen |
| Codex | Reads the pane screen |
| Kiro CLI | The agent reports its own state |
| agy (Antigravity CLI) | Reads the pane screen |

Two limits follow from screen detection. herdr marks a screen-detected agent `blocked` only when the screen matches approval, question, or permission UI it knows; an unrecognized prompt shows as `idle`, and no "needs you" notification arrives. agy also counts as idle at its prompt while background tasks still run, so its "finished" can come early. Check an idle agent before you type into it.

The herdr guide lists more than twenty supported agents, including OpenCode, Pi, GitHub Copilot CLI, Cursor Agent CLI, and Gemini CLI. Hmob's [release notes][hmob-changelog] list which of them also get slash-command suggestions.

## What you can do from the phone

A typical interaction: a lock-screen notification says Codex is blocked. You tap it, Hmob opens the Codex pane at the approval prompt, you read the command and approve. Back on the home screen, Kiro CLI shows as done, so you open its pane, read the summary, and send the next instruction.

- **Triage across hosts.** The home screen lists agents from every paired host. Agents that need you or have finished come first, each with its working directory.
- **Notifications per kind of agent.** Settings has separate blocked and done switches for each agent kind, plus one per host. You can get a notification when Codex is blocked without one every time an agy experiment finishes.
- **Answer in the agent's own terminal.** Approve or deny from the inbox, or use the key bar (`Esc`, `Ctrl`, `Tab`, arrows, herdr shortcuts) and a compose panel for longer instructions.
- **Slash commands.** Typing `/` suggests the current agent's built-in commands plus your own prompts, skills, and workflows from the host, for example Kiro prompts in `~/.kiro/prompts` or agy skills in `~/.gemini/config/skills` (agy keeps its configuration under `~/.gemini/config/`, separate from Gemini CLI's files).
- **Screenshots and documents.** Attach photos, PDFs, Office files, or text. The gateway saves them on the host and inserts the path into your prompt, so the agent can read the file. The app strips image metadata, including location, before upload.
- **Start a new agent.** With herdr TUI 0.9.5 or later, pick a host, a folder, and an installed agent, and Hmob opens it in a new workspace, tab, or split.
- **Read what the agents wrote.** The file browser opens project files, including PDF, Office, audio, and video.

## Setup: two commands and a QR code

Agents must run inside herdr on the host, so [install herdr][herdr-install] first; it has native builds for macOS, Linux, and Windows. Then install the app from the [App Store][hmob-appstore] or the [download page][hmob-download] (Android 10 or later).

On macOS or Linux, install the `hmob` gateway, the small program that connects the phone to herdr:

```bash
curl -fsSL https://hmob.app/install.sh | sh
hmob add
```

The script checks the archive against the release's `SHA256SUMS` from the same site, which catches a corrupted download but not a compromised site. To review before you run anything, save and read `install.sh`, download the archive and `SHA256SUMS` from the [download page][hmob-download], compare the hash yourself, and install with `sh install.sh --file ./hmob-<version>-<platform>.tar.gz`.

`hmob add` names the phone, prints a pairing QR code, and sets up a service that reconnects after a restart. In the app, tap **Scan the QR code on your computer** and confirm. With the default relay, no root, SSH keys, or inbound port are needed.

On Windows (x86_64), download the zip from the [download page][hmob-download], verify its SHA-256 hash, extract it, and run `.\hmob.exe add` in a normal (non-admin) PowerShell. Gateway binaries also exist for Apple silicon Macs and Linux `x86_64` and `aarch64`; Intel Macs are not supported.

## Connect the phone: relay, Tailscale, or WireGuard

```mermaid
flowchart LR
    P[Phone] -->|default| R[Hmob relay]
    P -.->|alternative| T[Tailscale, WireGuard, or your own relay]
    R --> G[hmob gateway]
    T -.-> G
    subgraph Host[Mac, Linux, or Windows host]
        G --> H[herdr]
        H --> A[Claude Code, Codex, Kiro CLI, agy]
    end
```

By default, `hmob add` registers the host with the free Hmob relay. The gateway dials out to the relay, so the host needs no open port and no VPN. Traffic between phone and gateway is end-to-end encrypted with a key from the pairing QR code, so the relay forwards only ciphertext. The relay does see connection metadata; the [privacy policy][hmob-privacy] describes what it keeps.

To keep session traffic off the Hmob relay, choose one of these setups from the [install guides][hmob-install]:

| Setup | What you run | Notes |
| --- | --- | --- |
| Tailscale | Gateway bound to the host's Tailscale address | Pair with `hmob pair --direct --url https://<tailscale-ip>:8443` |
| WireGuard | Your own tunnel to a server | Only the WireGuard UDP port is open |
| Your own relay | [Cloudflare relay][cf-relay] or [AWS relay][aws-relay] in your account | MIT-licensed, same end-to-end encryption |

Lock-screen notifications go through Hmob's push service in every setup. The host encrypts the notification text, including host, project, and agent names; the push service, Apple, and Google can see that a notification was sent and when. Android notifications need Google Play services, and you can switch notifications off per host.

## Security notes before you pair

A paired phone can type into your agents and open terminals as your host user, so treat it like shell access:

- **Read before you approve.** Approving from a phone is fast, which also makes it easy to approve something you did not read. Open the pane and read the full command or permission request; if you cannot see what will run, wait until you can.
- **Guard the QR code.** A relay pairing QR code does not expire after the first scan, so a screenshot or screen share of it is a credential. If someone else may have seen it, revoke that device and pair again.
- **Revoke lost devices.** `hmob devices` lists paired phones and when each was last seen; `hmob devices --revoke <id>` cuts one off.

The source of the app and the gateway is not published; the public [`hmob-app/support`][hmob-support-repo] repository is the issue tracker. The privacy statements are the developer's own, not an independent audit.

## When Hmob fits

Hmob fits if you already run several coding agents in herdr, especially across more than one host, and want to keep them moving while you are away from the desk. It is less useful in two cases:

- **Your agents do not run in herdr.** Hmob does not attach to plain `tmux` or `zellij` sessions.
- **The host sleeps.** A laptop that sleeps drops the gateway until it wakes; use a desktop or a cloud server for long runs.

To try the workflow before installing anything on a host, open the app and run the built-in demo, which uses a simulated host.

## Resources

- [Hmob website][hmob-site] and [quick start][hmob-start]
- [Hmob on the App Store][hmob-appstore] and [Android download][hmob-download]
- [Hmob install guides][hmob-install]
- [Gateway release notes][hmob-changelog]
- [herdr agents guide][herdr-agents]

---

<!-- Cover Image -->
[cover]: ./images/cover.png

<!-- Hmob -->
[hmob-site]: https://hmob.app/
[hmob-start]: https://hmob.app/start/
[hmob-appstore]: https://apps.apple.com/app/hmob/id6839903081
[hmob-download]: https://hmob.app/download/
[hmob-install]: https://hmob.app/install/
[hmob-changelog]: https://hmob.app/changelog/
[hmob-privacy]: https://hmob.app/privacy/
[hmob-support-repo]: https://github.com/hmob-app/support
[cf-relay]: https://github.com/hmob-app/cloudflare-relay
[aws-relay]: https://github.com/hmob-app/aws-relay

<!-- herdr -->
[herdr-site]: https://herdr.dev/
[herdr-install]: https://herdr.dev/tui/docs/install/
[herdr-agents]: https://herdr.dev/tui/docs/agents/

<!-- Related Articles (Internal Links) -->
[hmob-herdr-post]: {{< relref "/posts/2026/hmob-for-herdr-ios-agent-sessions/index.md" >}}
