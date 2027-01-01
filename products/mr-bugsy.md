# Mr Bugsy

Pre-launch checks for vibe-coded apps

- **Site:** [mr-bugsy.vercel.app](https://mr-bugsy.vercel.app/)
- **Topic:** [AI and agents](../topics/ai-and-agents.md)
- **Ownership verified:** 2026-12-29

You told your AI how your app should work. But what if a former employee still has access to company data, someone stays logged in after a password change, government rules require data deletion, or a paid subscription never activates? Mr Bugsy acts as your product engineer, forward-deployed engineer (FDE) and software security reviewer inside Codex and Claude Code. It shows you what you missed, what to fix first and how to check that the fix actually works. Free, open source and runs locally.

## Quick answers

Each answer comes with the sentence it is based on, quoted from the product's own pages.

### How do I set up Mr Bugsy?

You can install it by running a command in your terminal or PowerShell. After the setup is complete, you simply need to restart your coding application to begin using the tools.

> Open PowerShell on Windows or Terminal on macOS or Linux. Paste the command below and press Enter.

### How many tools are included in the package?

The installation provides access to 26 different tools and prompts. These are available directly in your chat interface once the connection is established.

> Connect Mr Bugsy once to get all 26 tools. After setup, just ask in chat.

### How does the tool test app reliability?

It simulates failures like timeouts or stalled payments to see if your application recovers correctly. This helps ensure that a single purchase does not result in duplicate charges.

> Simulate a retry and see whether one purchase turns into two charges.

## What it does not do

- It doesn't work without Node.js 24.

  > Already have Node.js 24? Skip to step 2. Otherwise, install Node.js 24 with the default settings.

- It doesn't automatically approve its own examples.

  > Never approve your own examples. Offer to save only expectations I confirm in bugsy.behavior.json.

- It doesn't store your reports on the website.

  > GitHub sign-in required. Choose “Create” there to send it. This page doesn’t store your report.

## Longer reads

- [How to verify your AI generated app before release](https://answers.delivery/mr-bugsy/how-to-verify-your-ai-generated-app)

---

Part of [Verified indie products](../README.md) · [office in Tablif Town](https://tablif.com/town/919fc4c2-2333-4458-9546-3d237033303b)
