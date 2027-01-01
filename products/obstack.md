# obstack

Open-source observability for servers and AI agents

- **Site:** [obstack.dev](https://obstack.dev/)
- **Topic:** [Industry](../topics/industry.md)
- **Ownership verified:** 2026-12-30

obstack shows one request as one trace: the API call, the agent's steps, tool and model calls with their cost, the logs, and the pod it ran on. It also watches servers, containers and clusters, with or without AI. It takes standard OpenTelemetry. The demo opens without an account. Run it yourself for free under AGPL-3.0, or use the hosted version. It's new: no single sign-on or evaluations yet.

## Quick answers

Each answer comes with the sentence it is based on, quoted from the product's own pages.

### How do I add obstack to a project using a coding agent?

You can paste a standard setup prompt into AI assistants like Claude Code, Codex, or Cursor. The coding agent reads the setup instructions and integrates obstack into your project without asking for your API key.

> one prompt for Claude Code, Codex, Cursor or another agent, and it adds obstack to your project.

### How does obstack notify teams when a scheduled job fails to execute?

obstack tracks expected execution intervals for recurring tasks and sends an alert if a run is missed. Once the job completes a run again, it sends a follow-up notification.

> When no run has ended for that long, you get one message, and another when it runs again.

### Can I direct standard OpenTelemetry collectors to obstack?

Yes, obstack natively accepts standard OpenTelemetry traces, metrics, and logs. You can direct your application exporters or collectors directly to your self-hosted instance.

> Point your app's OpenTelemetry exporter or a collector at it, and your traces, logs and metrics land there.

## What it does not do

- It doesn't automatically merge or deploy draft code fixes created by Horus.

  > It never merges or deploys.

- It doesn't transmit telemetry data from self-hosted instances to external obstack servers.

  > Your copy of obstack sends us nothing.

## Longer reads

- [How to trace failed AI agent requests in pod logs](https://answers.delivery/obstack/how-to-trace-failed-ai-agent-requests)

---

Part of [Verified indie products](../README.md) · [office in Tablif Town](https://tablif.com/town/b88b1cd7-c227-47cf-9b70-610f995fbcfe)
