# 03 — Technical Route Selection (Pointer)

*Series Navigation: [← 02 Architecture Blocks](02-architecture-blocks.md) · [01 Overview](01-overview.md) · **03 Technical Route Selection** · [04 Security & Governance](04-security-and-governance.md) · [05 Product & Architecture Directions](05-product-and-architecture-directions.md)*  
*Related: **The Long-Horizon Gap** (published) — https://cj9208.github.io/blog/ai_study/harness-engineering/long-horizon-reliability-dependency-chains/*

---

Grok Bot does **not** innovate at the harness-technique layer. Its task restatement, "corrections as code", opt-in skills, and blind evals are the same generic patterns used by Claude Code, Cursor, and `pstack`. The full treatment of those patterns lives in the published article that distilled this research:

> **The Long-Horizon Gap: Dependency Chains, Horizon Compression, and the Limits of Context Engineering**  
> https://cj9208.github.io/blog/ai_study/harness-engineering/long-horizon-reliability-dependency-chains/

This note therefore only records **which route Grok chose** on each axis, and points to the article for the mechanism. Grok's genuine differentiation is downstream — the runtime, identity, and ingress — covered in [02 Architecture Blocks](02-architecture-blocks.md), [04 Security & Governance](04-security-and-governance.md), and [05 Product & Architecture Directions](05-product-and-architecture-directions.md), not here.

---

## Capability-to-Choice Map

| Capability cell (see article) | Grok's choice | Notes / divergence |
| :--- | :--- | :--- |
| **Durable state** | Persistent account-scoped Linux VM (S3-synced FS + Chrome) | Extreme form: state survives across runs *and* across all bots on the account. Article §"Durable State & Shift Changes". |
| **Horizon compression** | Delegate repo-scale coding to Cloud Agents (Grok Build) | Narrows the bot's own dependent chain by handing the long tail downstream. Article §"Horizon Compression". |
| **Context & skill control** | Opt-in skills, ~100-skill ceiling, `disable-model-invocation`, task restatement | Commodity technique; article §"Context & Memory: Only the Delta". |
| **Verification** | "Corrections as Code" + secondary review agent + blast-radius checks | Commodity technique; article §"Recovery & Attribution". |
| **Permission & budget** | **Inherited human OAuth/Chrome identity** + plain-English rules + review agent | **Divergence (the cost side):** Grok optimizes adoption over isolation; probabilistic enforcement. See [04](04-security-and-governance.md). |
| **Attribution** | OTel export, audit logs (Enterprise tier) | Delegated to enterprise governance; article §"Evaluating Long-Horizon Systems". |

---

## One-Line Framing

> Grok Bot's bet is **not** a better harness — it is *where the agent lives* (persistent shared cloud VM), *who it is* (inherited human identity), *how it wakes* (cron + webhooks), and *what it delegates to* (coding agents). The harness techniques are the shared baseline; the product/runtime choices are the differentiator and the risk.

---

*Previous: [← 02 Architecture Blocks](02-architecture-blocks.md) | Next: [04 Security & Governance →](04-security-and-governance.md)*
