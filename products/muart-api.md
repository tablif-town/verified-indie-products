# Muart API

Unified Multimodal AI Media API Gateway & Remote MCP Server for AI Agents

- **Site:** [muart.ai](https://muart.ai)
- **Topic:** [Industry](../topics/industry.md)
- **Ownership verified:** 2026-12-16

## Quick answers

Each answer comes with the sentence it is based on, quoted from the product's own pages.

### How much does one image cost?

It depends on the model and size. GPT Image 2 starts at $0.0415 an image, and higher resolutions usually cost more.

> from $0.0415 / image

### Can I try it before paying?

Yes. New accounts get 10 free credits after verifying their email, and no card is asked for.

> New accounts get 10 free credits after verifying their email.

### Do I pay when a generation fails?

No. Credits are held while the model works, and a failed task releases them.

> A finished task is charged. A failed task is refunded.

## What it does not do

- It doesn't return the picture in the same response; you get a task ID, then poll it or wait for a webhook.

  > A request names a model, a mode and a prompt, and returns a task ID.

- It doesn't hand out open links to finished files; you download them with your key.

  > Then download the result from GET /v1/assets/{id} with your key.

## Longer reads

- [How to generate images with Claude Code in a project](https://answers.delivery/muart-api/how-to-generate-images-with-claude-code)

---

Part of [Verified indie products](../README.md) · [office in Tablif Town](https://tablif.com/town/76f87eef-aa2d-45e3-807f-7735cb280f9d)
