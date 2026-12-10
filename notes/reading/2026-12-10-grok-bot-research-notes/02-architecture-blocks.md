# 02 — System Architecture: Block-by-Block Deep Dive

*Series Navigation: [← 01 Overview](01-overview.md) · **02 Architecture Blocks** · [03 Technical Route Selection](03-technical-route-selection.md) · [04 Security & Governance](04-security-and-governance.md) · [05 Product & Architecture Directions](05-product-and-architecture-directions.md)*

---

This note walks through the **four architectural blocks** introduced in [01 Overview](01-overview.md#2-top-down-architecture-map), moving top-down from trigger ingestion to external execution.

---

## 1. Block 1: Ingress & Collaboration Layer

This layer connects Grok Bot to workplace channels and automates *when* bots activate without waiting for manual prompts in a browser chat tab.

* **Time-Based Schedules (Cron Routines):** Trigger recurring workflows such as morning briefings, daily inbox triage, or weekday CI monitoring.
* **Event-Driven Webhooks:** Listen natively for external events across **Slack**, **Microsoft Teams**, incoming email, **GitHub**, **Linear**, **Sentry**, and **PagerDuty**.
* **Live Meetings & Video Calls (Grok Bot 1.0):** Bots can join calls/meetings to capture action items and route follow-up work back to engineering or operations threads.
* **Inter-Bot Triggers & Marketplace Templates:** Bots can mention and trigger one another in shared threads. Pre-configured templates in the **Grok Bot Marketplace** (`grok.com`)—such as Lauren Tan's **Engineering Lead** bot—bundle trigger cadences and role playbooks (`engineering-lead-onboard`, `decompose`, `chase`, `pr-attribution`, `digest`) with low-noise notification rules (staying silent unless blocked or ready to merge).

---

## 2. Block 2: Agent Harness & Control Plane

While the foundation model provides reasoning, the **Harness** owns everything the model cannot maintain natively across runs: identity, context assembly, skill routing, safety gating, and quality evaluation.

```mermaid
flowchart LR
    In["Trigger Payload + Identity"] --> Ctx["Context & Skill Loader"]
    Ctx --> Restate["Task Restatement & Model Loop"]
    Restate --> Gate{"Review Agent & NL Policy"}
    Gate -- "Allowed" --> Exec["Dispatch to VM or Connector"]
    Gate -- "High Risk / Blocked" --> Human["Human Approval Escalation"]
```

* **Context & Durable Memory:** Injects user identity, access scopes, company knowledge bases, and prior Slack/thread history into the active session.
* **Skill Management (Grok's choices only):** The generic skill-routing and working-memory-hygiene mechanisms — task restatement, `SkillOpt`, blind evals, ghost-action isolation — are not Grok-specific; their mechanisms live in [03 Technical Route Selection](03-technical-route-selection.md) and the published long-horizon article. Grok's own decisions reduce to: a practical **~100-skill ceiling**, opt-in gating of heavy skills (`disable-model-invocation`), and lean per-role playbooks.
* **Policy & Safety Guardrails:** Users write operational boundaries in plain English (*Settings > General > Agent*). High-risk actions (financial transactions, public posts, destructive edits) are intercepted by a **secondary review agent** that checks allow/block rules and escalates to a human when approval is needed.

---

## 3. Block 3: Execution & Persistence Runtime (Shared Cloud Computer)

Instead of spinning up disposable containers per prompt, Grok Bot provisions a **persistent Linux virtual machine** scoped to the user account.

* **MicroVM Isolation & Cloud Sync:** User workspaces run inside isolated microVM/container boundaries (e.g., Docker/Firecracker layers), with filesystem and environment state periodically synchronized to cloud object storage (such as AWS S3).
* **Shared Computer Across All Bots:** Every specialized bot created under a single user account shares the **exact same VM**—the same filesystem, CLI tools, credentials, and Chrome profile. This makes cross-bot handoffs frictionless (Bot A writes a file; Bot B reads it immediately), though it removes intra-account security isolation (see [04 Security & Governance](04-security-and-governance.md)).
* **Persistent Desktop + Real Chrome:** The VM runs a full Linux desktop environment hosting a real **Google Chrome** instance with durable cookies and logged-in sessions, alongside a full bash/Python terminal runtime.
* **Idle Sleep Lifecycle (~5 Minutes):** To control compute costs, the VM automatically sleeps after roughly 5 minutes of perceived inactivity (no active chat or open remote desktop). Long-running background jobs (compiles, scrapes, large test suites) can be interrupted unless kept alive via detached execution (`nohup`/`setsid`) paired with periodic watcher pings.

---

## 4. Block 4: Action & Delegation Targets (Dual-Path + Handoffs)

When a bot acts on external systems, the architecture routes through one of three paths depending on what interface the target supports:

```mermaid
flowchart TD
    Action["Planned External Action"] --> Check{"Target has API or MCP?"}
    Check -- "Yes" --> PathA["Path A: OAuth Connector / MCP Server"]
    Check -- "No (UI only)" --> PathB["Path B: Real Chrome + GUI Computer Use"]
    Action -- "Repo-scale coding task" --> PathC["Path C: Cloud Coding Agent (Grok Build)"]
```

* **Path A — Connectors & MCP (Preferred):** Account-wide OAuth integrations (Gmail, Slack, GitHub, Notion, Google Calendar) execute through a backend connector service so raw OAuth tokens stay off the VM filesystem. Custom **Model Context Protocol (MCP)** servers and remote HTTPS connectors extend this path to internal tools.
* **Path B — Real Chrome & Computer Use (Fallback):** For legacy apps or dashboards without APIs, the bot falls back to controlling Chrome visually inside Block 3—reusing authenticated browser sessions to click, fill forms, and verify UI state.
* **Path C — Coding Agent Delegation:** For multi-file software engineering, Grok Bots scope tasks and hand them off to cloud coding agents (**Cursor Projects / Grok Build**), which implement, test, verify, and open pull requests in isolated code sandboxes before reporting CI/PR status back to Block 1.

---
*Previous: [← 01 Overview](01-overview.md) | Next: [03 Technical Route Selection →](03-technical-route-selection.md)*
