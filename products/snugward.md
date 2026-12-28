# Snugward

Find leaked API keys on your Mac and clear out the junk

- **Site:** [snugward.site](https://snugward.site/)
- **Topic:** [Data](../topics/data.md)
- **Ownership verified:** 2026-12-24

Snugward checks your Mac for what gets left lying around: live API keys in your code, git history andenv files, risky settings and login items, and gigabytes of junk. It masks every secret it finds, explains how to fix each problem, clears only the junk you approve, and can block the next leak at git commit. Everything runs on your Mac, with no account and no telemetry. The app is $5, once, for Apple silicon Macs on macOS 14 or later. The key scan is free: npx snugward-scan \~

## Quick answers

Each answer comes with the sentence it is based on, quoted from the product's own pages.

### Does Snugward send scanned secrets to a cloud server?

No, Snugward does not upload any secrets or check results to remote servers. Everything remains locally on your machine.

> Snugward has no server to send anything to. Every check, the dashboard and your history live on your machine.

### Is Snugward notarized by Apple?

Snugward is not currently notarized by Apple. First-time users need to open System Settings, go to Privacy & Security, and choose Open Anyway to launch the app.

> It isn’t notarized by Apple yet, so the first time, go to System Settings › Privacy & Security and click Open Anyway.

### Does Snugward require a recurring subscription fee?

No, Snugward is available as a single one-time purchase without any recurring subscription fees.

> Every feature in the app, one price. Pay once: no subscription and nothing to renew.

## What it does not do

- It doesn't run on Windows operating systems or Intel-based Mac computers.

  > Snugward runs on Macs with Apple silicon.

- It doesn't upload code, settings, or credentials to any remote server.

  > Snugward has no server to send anything to.

- It doesn't come notarized by Apple yet upon initial download.

  > It isn’t notarized by Apple yet, so the first time, go to System Settings › Privacy & Security and click Open Anyway.

## Longer reads

- [How to find exposed API keys in git history](https://answers.delivery/snugward/how-to-find-exposed-api-keys-in-git-history)

---

Part of [Verified indie products](../README.md) · [office in Tablif Town](https://tablif.com/town/856eba0a-661d-4d9c-bdbf-039bb89c00c3)
