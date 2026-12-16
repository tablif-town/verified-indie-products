# Olympus Coder

Open-source desktop & VPS workbench for 18+ AI coding agents

- **Site:** [github.com/martianacademy/olympus-coder](https://github.com/martianacademy/olympus-coder)
- **Topic:** [Marketing and sales](../topics/marketing-and-sales.md)
- **Ownership verified:** 2026-11-29

Olympus Coder is a free, Apache-2.0 desktop workbench and zero-Electron headless VPS server that unifies Claude Code, Codex, Antigravity, Ollama, and 18+ ACP coding agents in one workspace. Switch agents mid-project with shared memory, delegate tasks to parallel sub-sessions in isolated Git worktrees, review per-hunk diffs with 1-click Undo, reset bloated sessions via Fresh Context Carryover, and control runs or live terminals from your phone over local LAN or an E2E-encrypted relay.

## Quick answers

Each answer comes with the sentence it is based on, quoted from the product's own pages.

### Is Olympus Coder free?

Yes. It is free, open source under Apache-2.0, and has no login wall.

> 100% Free · Zero Login Wall

### Which agents can I use in it?

Claude Code plus 18 free-tier coding CLIs and local Ollama, and more agents from the ACP Registry.

> Install, authenticate, and rotate across Claude Code, 18 free-tier coding CLIs, and Local Ollama

### Can I control it from my phone?

Yes. Both the desktop app and the headless server open in your phone's browser: on the same Wi-Fi, or from anywhere over an end-to-end encrypted relay. You pair by scanning a QR code.

> Headless Linux / macOS VPS Server (Zero Electron, Control from Phone or Browser)

### Which operating systems does it run on?

macOS, Windows and Linux as a desktop app. There are installers for Apple Silicon and Intel Macs, Windows 10/11 x64, and Debian/Ubuntu or any distro through an AppImage.

> Desktop App (macOS · Windows · Linux)

### Can I run it on a server with no desktop?

Yes. A headless server for Linux or macOS runs without Electron, and you control it from a phone or a browser.

> Headless Linux / macOS VPS Server (Zero Electron, Control from Phone or Browser)

### Do I need a separate login for Claude Code?

No. Olympus reuses the login of the claude CLI you already have, with a Pro, Max or API plan.

> Reuses existing claude CLI login

### Can several agents work at the same time without clashing?

Yes. Tasks can be handed to parallel sub-sessions. In a git repo each one can run in its own Git worktree, so they never share a working copy. Worktrees are optional.

> delegate tasks to parallel sub-sessions in isolated Git worktrees

### What do the agents share with each other?

A common \~/.olympus folder: MEMORY.md, INSTRUCTIONS.md, BUGS.md, AGENTS.md, skills and cross-agent session transcripts, instead of a separate folder per vendor.

> Every agent shares MEMORY.md, INSTRUCTIONS.md, BUGS.md, AGENTS.md, skills, and cross-agent session transcripts

### Is the source code open?

Yes. Olympus Coder is released under the Apache-2.0 license and the code is public on GitHub.

> Olympus Coder is a free, Apache-2.0 desktop workbench

### Can I add MCP servers for my agents?

Yes. The MCP tab lets you add one of 47 official endpoints, search a registry, or enter your own URL or command.

> Add server: 47 official endpoints, registry search, or your own URL or command.

### Can I check an agent's changes before keeping them?

Yes. You review diffs hunk by hunk, and a single click undoes a change.

> review per-hunk diffs with 1-click Undo

### Can the agents use other apps on my Mac?

Only if you turn it on. Mac app control is experimental and off by default, each app is approved once per chat, and password fields are off limits.

> Mac apps (experimental, off by default)

## What it does not do

- It doesn't ship code-signed installers yet, so macOS and Windows may warn on first launch.

  > Builds are not code-signed yet

- It doesn't lift the usage limits of each AI provider; free allowances depend on the provider.

  > Upstream quotas are governed by each provider.

## Longer reads

- [How to run Claude Code in a desktop app on Linux](https://answers.delivery/olympus-coder/claude-code-desktop-app-linux)
- [For developers after an open source Claude Code alternative](https://answers.delivery/olympus-coder/for-developers-searching-for-an-open-source-claude-cod)
- [How to run multiple Claude Code agents at once](https://answers.delivery/olympus-coder/run-multiple-claude-code-agents-at-once)

## Raced against well-known names

- [Conductor vs Zed vs Warp for running Claude Code, Codex and other coding agents side by side from one app, and the dark horse](https://darkhorsepick.com/conductor-vs-zed-vs-warp-for-running-several-coding-agents)

---

Part of [Verified indie products](../README.md) · [office in Tablif Town](https://tablif.com/town/6af5a411-1102-4088-a467-7f5b51585c93)
