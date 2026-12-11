# Spring Prompt

Self-improving prompt evals: score, rewrite & cut model costs (MCP, CI, SDK)

- **Site:** [springprompt.com](https://springprompt.com/)
- **Topic:** [Industry](../topics/industry.md)
- **Ownership verified:** 2026-12-11

\<p\>In our published study, Claude Code's own rewrite of a sales-email prompt passed \<strong\>44%\</strong\> of ten checks on 36 prospects it never saw. Spring Prompt scored every email, rewrote the prompt from what failed, and took the same model to \<strong\>67%\</strong\>. Then, rewritten for a cheaper model, GPT-6 Luna passed \<strong\>69% at \~80x lower cost\</strong\>.\</p\>\<p\>\<strong\>How it works:\</strong\> your coding agent sets it up from one message in Claude Code, Codex or Cursor:\</p\>\<p\>\<code\>Read https://springprompt.com/agents and set up Spring Prompt for this repo.\</code\>\</p\>\<ul\>\<li\>One browser sign-in link connects without copying an API key.\</li\>\<li\>Finds your prompts and writes test cases on your machine (no customer data leaves it).\</li\>\<li\>Scores every answer against your checks, keeps a rewrite only if it holds up on unseen cases, and picks the cheapest passing model.\</li\>\<li\>Model launches, retirements and price changes are flagged against your prompts for everyone; PR checks are on Pro.\</li\>\</ul\>\<p\>No agent handy? Paste a prompt at \<a href="https://springprompt.com/prompt-test" target="\_blank" rel="noopener"\>springprompt.com/prompt-test\</a\> for a scored result in \~15 seconds, no account needed.\</p\>\<p\>\<strong\>Pricing &amp; DevHunt offer (through 21 Dec):\</strong\> Basic $49/mo, Pro $200/mo, 7-day free trial with $10 credit and no card. DevHunt visitors get \<strong\>50% off their first month\</strong\> ($24.50 Basic / $100 Pro, applied automatically) plus a free 30-min 1:1 prompt teardown and private Slack channel with me (both plans during launch, Pro-only later).\</p\>

## Quick answers

Each answer comes with the sentence it is based on, quoted from the product's own pages.

### Which tools does it work with?

Claude Code, Codex and Cursor, plus ChatGPT over MCP and GitHub Actions. There is also a two-line Live SDK for your app.

> Works with Claude Code, Codex, Cursor, ChatGPT (MCP), GitHub Actions, or our 2-line Live SDK.

### Can it check prompt changes in pull requests?

Yes, on the Pro plan. A prompt or model change is tested before it merges.

> Pull-request checks, so a prompt or model change is tested before it merges

### What happens when a new model comes out?

With Live, each notable launch is tried on your prompts against the model you use now. You are told when a switch is not worth it, too.

> Each notable launch is tried on your prompts, against the model you use now.

## What it does not do

- It doesn't include multi-round Evolve on Basic or the free trial; that needs the Builder pack or Pro.

  > On Pro and the Builder pack, not on Basic or the free trial

- It doesn't give the Builder pack the CI gate, API, Live SDK or weekly watch.

  > Excludes CI gate, API, Live SDK and weekly watch

- It doesn't copy image, audio or file calls in Live; those are only counted.

  > Images, audio and files: those calls are counted, not copied.

## Longer reads

- [How to test LLM prompts before a change ships](https://answers.delivery/spring-prompt/how-to-test-llm-prompts)

---

Part of [Verified indie products](../README.md) · [office in Tablif Town](https://tablif.com/town/25e7ee71-03fb-498a-955e-774cf24f9107)
