# AIScrubber

Mask secrets, EXIF & hidden chars before pasting to AI

- **Site:** [aiscrubber.poorvithmp.com](https://aiscrubber.poorvithmp.com/)
- **Topic:** [AI and agents](../topics/ai-and-agents.md)
- **Ownership verified:** 2026-12-24

Clean sensitive logs, prompts, and screenshots locally before sharing with AI or issue trackers. Runs in browser memory, via npx aiscrubber CLI and pre-commit checks, or as a local stdio MCP server with reversible session-key prompt masking.

## Quick answers

Each answer comes with the sentence it is based on, quoted from the product's own pages.

### Do I need to create an account to use AIScrubber?

No, you can use the web tools immediately in your browser without creating an account.

> Open one from the Products menu. Nothing you paste or drop leaves the tab, and there's no account.

### What are the system requirements for running the CLI?

You need Node 18 or a newer version installed to execute the CLI commands.

> One command. Node 18 or newer, nothing to install first.

### How does the pre-commit hook protect my code?

It scans staged git files automatically and blocks the commit if secret patterns or passwords are found.

> Check staged changes and fail the commit when a key or password is about to go in.

## What it does not do

- It doesn't support stripping metadata from PDF or audio files.

  > PDF and audio files aren't supported, because rewriting them byte by byte can break them.

- It doesn't verify cryptographic signatures on C2PA content credentials.

  > It finds C2PA markers but doesn't check their signatures or tell you who made the image.

- It doesn't catch unlabeled passwords or arbitrary names inside plain text.

  > A name inside a sentence, or a password with no label around it, can slip through.

## Longer reads

- [How to remove API keys before pasting to ChatGPT](https://answers.delivery/aiscrubber/how-to-remove-api-keys-before-pasting-to-chatgpt)

---

Part of [Verified indie products](../README.md) · [office in Tablif Town](https://tablif.com/town/c96165a8-deba-4329-abc8-1f4fa6c8656d)
