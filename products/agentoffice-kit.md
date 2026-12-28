# AgentOffice Kit

A virtual office for AI agents, with human approval

- **Site:** [agentoffice-kit.vercel.app](https://agentoffice-kit.vercel.app/)
- **Topic:** [Industry](../topics/industry.md)
- **Ownership verified:** 2026-12-23

AgentOffice Kit is a Next.js starter kit that gives AI agents a 3-desk virtual office: Scout finds, Analyst checks, and a human Approval Desk decides before anything exports. It includes a hard USD budget cap that halts runs before the next LLM call, BYOK for OpenAI/Gemini-compatible keys, modular scraping adapters (Jina/Firecrawl or your own Playwright worker), and Polar checkout wiring. The live demo runs in mock mode at $0 — no API key needed. One-time pricing: $79 / $149 / $299.

## Quick answers

Each answer comes with the sentence it is based on, quoted from the product's own pages.

### Do export webhooks trigger automatically when an agent finishes?

No, exports and webhooks remain locked until a team member manually approves the output at the Approval Desk.

> CSV, JSON and webhook export stay locked until a human clicks Approve.

### What updates are included with the Solo plan?

The Solo plan includes 12 months of updates along with self-hosted scraper worker Dockerfiles and launch assets.

> 12 months of updates

### Is white-label deployment supported for agency clients?

Yes, the Agency plan provides a multi-client license designed for agency teams deploying agent builds for clients.

> Multi-client / multi-product license

## What it does not do

- It doesn't run browser automation directly inside serverless routes.

  > No browser automation inside serverless routes.

## Longer reads

- [How to prevent runaway API costs for AI agents](https://answers.delivery/agentoffice-kit/prevent-runaway-api-costs-for-ai-agents)

---

Part of [Verified indie products](../README.md) · [office in Tablif Town](https://tablif.com/town/f1ed4c44-6cf4-47ef-a0aa-9001cecd8ce3)
