# SkeletIQ

Turn an idea or a repo into a spec your AI agent can follow

- **Site:** [skeletiq.com](https://skeletiq.com/)
- **Topic:** [AI and agents](../topics/ai-and-agents.md)
- **Ownership verified:** 2026-12-25

SkeletIQ is the architecture layer for AI coding agents. Describe a system, or import a repo you already have, and get an architecture on a canvas you can edit. It's checked for weak points, cost, load and compliance. Your agent then gets the design as a brief and a build order over MCP, and check\_drift shows what was built, what's missing and what was never designed. Works with Claude Code and opencode. Public beta, with 7 days of Pro free and no card needed.

## Quick answers

Each answer comes with the sentence it is based on, quoted from the product's own pages.

### How many credits do free accounts receive each month on SkeletIQ?

Free accounts receive 200 credits per month, which covers roughly three architecture generations. New accounts also get 7 days of Pro for free without needing a credit card.

> 200 credits/month — roughly 3 generations

### Under what open-source license is the SkeletIQ MCP server released?

The SkeletIQ MCP server is open-source under the MIT license. It runs locally on your machine over stdio.

> Runs on your machine over stdio. MIT-licensed.

### Which files are automatically skipped when SkeletIQ scans a repository locally?

Local codebase scans skip files containing secrets such as .env, key files, credential files, and Terraform variable or state files. They also ignore test fixture directories.

> The scan skips files named like secrets, such as .env, key files, credential files and Terraform variable and state files.

## What it does not do

- It doesn't open individual files larger than 1 MB during repository codebase imports.

  > Largest file opened: 1 MB

- It doesn't allow repository codebase scans to run longer than 60 seconds.

  > Longest scan (seconds): 60

- It doesn't send codebase import payloads that exceed 900,000 bytes.

  > Largest import sent: 900,000 bytes

## Longer reads

- [How to prevent AI coding agent architectural drift](https://answers.delivery/skeletiq/how-to-prevent-ai-coding-agent-drift)

---

Part of [Verified indie products](../README.md) · [office in Tablif Town](https://tablif.com/town/2bd5dfa8-d733-4b5d-90e6-be539f8fdd25)
