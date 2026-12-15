# Andro.io MCP

Google Play app data for your Claude or ChatGPT agent

- **Site:** [mcp.andro.io](https://mcp.andro.io/)
- **Topic:** [Work and office](../topics/work-and-office.md)
- **Ownership verified:** 2026-12-13

A free, no-signup MCP server that lets your own AI agent (Claude, ChatGPT, Cursor or any MCP client) research the Android app market. Search apps by keyword, pull full app details (description, release notes, screenshots, version, price, Play link), browse US Google Play top charts by category, and look up developers ranked by the Andro.io Developer Power Index.

## Quick answers

Each answer comes with the sentence it is based on, quoted from the product's own pages.

### What transport protocol does Andro.io MCP use?

It uses Streamable HTTP POST requests to deliver JSON responses. It operates statelessly without SSE streams or session identifiers.

> Transport: Streamable HTTP, POST https://mcp.andro.io/mcp, JSON responses (no SSE stream, stateless — no session id).

### Which store region is used for category charts?

Category top charts display rankings from the US Google Play store. Results return top-ranked apps ordered best first.

> Top-ranked apps of one category (US Google Play charts), best first.

### Can connected AI tools edit or write app data?

No, all provided tools are read-only. They return the same JSON data as the Andro.io REST API and cannot modify records.

> All tools are read-only and return the same JSON as the Andro.io REST API.

## What it does not do

- It doesn't allow more than 60 requests per minute per IP without an API key.

  > Without a key the server allows 60 requests per minute per IP.

- It doesn't provide category charts for regions outside the US.

  > Top-ranked apps of one category (US Google Play charts), best first.

## Longer reads

- [How to search Android apps with AI agents](https://answers.delivery/androio-mcp/how-to-search-android-apps-with-ai-agents)

---

Part of [Verified indie products](../README.md) · [office in Tablif Town](https://tablif.com/town/570a5c61-14d6-4b42-9986-7651448fec9d)
