# Oplema

We make sense of your data

- **Site:** [oplema.com](https://oplema.com)
- **Topic:** [Education](../topics/education.md)
- **Ownership verified:** 2026-12-07

## Quick answers

Each answer comes with the sentence it is based on, quoted from the product's own pages.

### Do new users get free cloud credits upon email verification?

Yes, verifying your email provides $10 of cloud credits once, which remain valid for 3 months.

> Verify your email and you also get $10 of cloud usage once, for 3 months

### How much does data transfer cost after the initial free amount?

Connector transfers are free up to 50 MB per run, after which usage costs $0.01 per GB.

> Each read or write through a connector is free up to 50 MB, then $0.01 per GB.

### Are local files uploaded to external servers when processing data?

No, data files processed locally on your computer stay on your machine and are not sent to cloud servers.

> Local files never leave you

### Can I share a dashboard with people who have no account?

Yes. You publish a dashboard at its own link, and people who open that link do not need an account or a paid seat.

> Publish a dashboard at its own link. Link viewers don't need an account.

### Does the AI assistant calculate the numbers itself?

No. Elara builds the steps, but every calculation runs in DuckDB inside the Oplema engine, so the same steps on the same data give the same result.

> Every calculation runs in DuckDB in our engine, not in the model. The same steps on the same data give the same result.

### Can a dashboard refresh on its own when the data changes?

Yes, on Oplema Cloud. Cloud publishes the chart and reruns the flow when the data changes, which uses cloud usage rather than the free local mode.

> Cloud publishes the chart and reruns the flow when the data changes.

### Do I need to install anything to try it?

No. Oplema runs locally in your browser, or on Oplema Cloud servers if you choose cloud runs.

> locally in your browser or on Oplema Cloud servers

### Can I take a flow outside Oplema as code?

Yes, as Python. Flows can be exported as Python, but not as SQL.

> Python, not SQL

### Can a published dashboard link be password protected?

Not yet. Published links cannot be locked with a password or limited to a domain; it is on the roadmap.

> No. On the road map

### How large a file can I work with locally?

It depends on your computer's memory. The team has run 1 million rows with more than 10 columns through demanding steps.

> Depends on memory. We've run 1M rows with 10+ columns doing challenging operations

### Do you charge per seat?

No. Starter, Regular and Scale have no seat fees, and viewers are free.

> Starter, Regular and Scale have no seat fees, and viewers are free.

### How long can a cloud run take?

Up to 5 minutes per run, for both on-demand and scheduled runs. Boot time and failed runs count toward usage.

> Up to 5 minutes a run; boot time and failed runs count.

### Can I build in Oplema from Claude or another agent?

Yes. You can connect over MCP through a CLI or an app such as ChatGPT or Claude.

> Connect with MCP through CLI or an App like ChatGPT or Claude

### Can Oplema write results back to my database or spreadsheet?

For many sources, yes. It reads from 20 sources and writes back to 13, including databases and Google Sheets; business apps such as HubSpot or Stripe are read only.

> Oplema reads from 20 sources and writes results back to 13 of them.

## What it does not do

- It doesn't allow cloud execution runs to exceed 5 minutes per run.

  > Up to 5 minutes a run; boot time and failed runs count.

- It doesn't write back output data to business applications like HubSpot, Notion, or Stripe.

  > Oplema reads from 20 sources and writes results back to 13 of them.

- It doesn't make connector transfers free beyond 50 MB per transfer.

  > Connector reads and writes over 50 MB per transfer use cloud usage, even in a local run.

## Longer reads

- [How to build an automated monthly report from exports](https://answers.delivery/oplema/automated-monthly-report)
- [How to trace raw data numbers back to source](https://answers.delivery/oplema/how-to-trace-raw-data-numbers-back-to-source)

---

Part of [Verified indie products](../README.md) · [office in Tablif Town](https://tablif.com/town/106e15f1-1b8c-444c-bb9d-9e167e085c42)
