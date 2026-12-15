---
title: "The r^H Law: Why Long-Horizon Reliability Is a Dependency-Chain Problem"
date: 2026-12-10T12:44:57+08:00
lastmod: 2026-12-15T19:44:04+08:00
draft: false

description: "Once an agent must run for hours or days, the dominant failure stops being a missing guardrail and becomes the compounding probability of a long dependency chain. This article extends the harness thesis from boundary design to horizon length: success decays as r^H, context engineering is necessary but not sufficient, and the exponential lever is lowering the effective number of dependent steps."
summary: "Success decays as r^H. Context engineering is necessary but not sufficient; the exponential lever is reducing the effective number of dependent steps (horizon reduction)."

categories:
  - "AI Study"
tags:
  - "Harness Engineering"
  - "LLM"
  - "AI Agents"

slug: "long-horizon-reliability-dependency-chains"
---

This article extends the [Harness Engineering series](https://cj9208.github.io/blog/ai_study/harness-engineering/) from boundary design to time. [01](https://cj9208.github.io/blog/ai_study/harness-engineering/from-prompts-to-autopilot-why-harness-engineering-is-the-true-key-to-llm-reliability/) introduced the **ETCLOVG** seven-layer framework and laid out each layer; later pieces deepened individual layers ([02](https://cj9208.github.io/blog/ai_study/harness-engineering/the-algorithm-of-compute-why-modern-agent-harnesses-focus-80-of-their-design-on-context-management/)/[04](https://cj9208.github.io/blog/ai_study/harness-engineering/the-systems-engineering-of-llm-context-management/) Context, [03](https://cj9208.github.io/blog/ai_study/harness-engineering/beyond-the-echo-chamber-engineering-resilient-llm-agent-harnesses/) Lifecycle and deterministic guardrails, [06](https://cj9208.github.io/blog/ai_study/harness-engineering/the-comparator-trap-why-high-stakes-ai-fails/) Verification). This piece takes that map as given and asks a single question: what changes when **a run must last hours or days**? The key observation is that once runs get long, the dominant failure is the compounding probability of a long dependency chain, and the decisive variable is how many dependent steps a task forces to run in series.

Section 1 derives the $r^H$ law and the two levers it leaves — lower the effective $H$ (**horizon reduction**) or keep $r$ from decaying (**reliability preservation**). Section 2 covers horizon reduction across E, T, L, and G; section 3 covers reliability preservation across C, O, and V; and section 4 closes with the synthesis.

## 1. The r^H Law: Long Is a Dependency Chain

If each step in a chain succeeds with probability $r$ given that the steps before it succeeded, a task of $H$ such dependent steps succeeds with probability about $r^H$. Long-horizon failure is multiplicative, not additive. Errors do not average out over a long run; they compound.

A simple model makes the trade-off visible:

| Per-step $r$ | 10 steps | 20 steps | 50 steps | 100 steps |
| :--- | :--- | :--- | :--- | :--- |
| 0.90 | 0.35 | 0.12 | 0.005 | ~0.00003 |
| 0.95 | 0.60 | 0.36 | 0.08 | 0.006 |
| 0.99 | 0.90 | 0.82 | 0.61 | 0.37 |

Even at 95% per-step reliability, a level that looks excellent in a demo, a 100-step run has only about a 1-in-170 chance of staying error-free without intermediate correction.

The arithmetic leaves exactly two levers:

* **Preserve $r$** — harness choices that keep $r$ from decaying over a long run; call this **reliability preservation**. Stronger base models raise $r$ itself, but that is upstream of harness design.
* **Lower the effective $H$** — reorganize the task so fewer steps depend on each other; call this **horizon reduction**.

## 2. Changing the Chain: Horizon Reduction

The compounding failure above is not really about the number of steps. It is about their **serial dependency**: each decision becomes a premise for the next. Take a concrete case: an agent migrating a 50-endpoint legacy service to a new framework, one endpoint per dependent step. The naive harness migrates endpoints one at a time, so each adds a dependent step; even at $r = 0.95$, the 50-step chain succeeds with probability $0.95^{50} \approx 8\%$. Horizon reduction works by reorganizing the task, not by making it less demanding.

Horizon reduction is not a new layer. It reassigns work to four existing layers — the **Tool interface (T)**, **Lifecycle and orchestration (L)**, and **Execution environment (E)** at design time, and **Governance (G)** at run time — turning each from a single-loop helper into chain-shortening machinery. Three representative moves, applied to the migration case:

* **Action abstraction (T, fewer steps).** Fold several fragile steps into one atomic tool — here, wrapping build, typecheck, test, and rollback into a single `migrate_and_verify` tool. The five serial steps collapse into one failure surface, and the Tool layer absorbs what would otherwise be five separate chances to fail.
* **Planner–Worker split (L + E, independent chains).** In this migration, a frontier model maps the dependencies once and emits isolated per-endpoint specs; cheaper workers migrate endpoints in parallel sandboxes. Orchestration (L) fans the serial chain out, and the Execution environment (E) isolates each worker so one failure cannot reach another, turning one 50-step chain into 50 short, independently retryable chains. This only works where the dependency map really splits cleanly — Anthropic's parallel-Claude experiment shows the boundary: independent failing tests parallelized cleanly across 16 agents, while one kernel-wide task made every agent collide on the same bug.
* **Containment (G, cut the chain at run time).** These are the Draft-Commit mechanisms [03](https://cj9208.github.io/blog/ai_study/harness-engineering/beyond-the-echo-chamber-engineering-resilient-llm-agent-harnesses/) owns: a seam gate verifies each stage before the next consumes its output; once a bad step is located, the run rolls back to the last green checkpoint — and, where a step has already produced external side effects, applies a compensating action — rather than rerunning from the failed step alone, which would leave those effects in place. Structurally this is the same lever as the two moves above, applied after the run starts rather than when the task is planned.

```mermaid
flowchart LR
    subgraph Naive ["Naive chain: H = 50, r = 0.95, ~8%"]
        direction LR
        E1["EP 1"] --> E2["EP 2"] --> E3["..."] --> E50["EP 50"]
    end

    subgraph Reduced ["Reduced: plan, fan out, retry behind gates"]
        direction LR
        Plan["1. Planner: dependency map"] --> Fan["2. Isolated workers + atomic tools"]
        Fan --> Gate{"3. Seam gate / rollback"}
    end
```

The illustration shows how the arithmetic changes. The 50 serial endpoints become 50 short, isolated subtasks that can be tested and retried independently, so the chain collapses to a short plan–fan-out–gate backbone; the 50-step product is no longer paid in one pass, and residual risk sits at the gates and the integration seams.

## 3. Defending the Rate: Reliability Preservation

Reliability preservation does not reshape the chain; it keeps $r$ from decaying and makes that decay visible. The three remaining layers address what happens after $H$ is lowered: long runs lose state across interruptions (C), bury the step that broke $r$ (O), and hide a decaying $r$ behind a single pass rate (V).

**Context management (C): durability is the precondition.** Context management techniques — structured plans, concise progress logs, reset-and-rehydrate loops — are routine at short horizon. At long horizon durability becomes a precondition: crashes, approval pauses, and shift changes discard the window outright, so external truth must survive what the window cannot — durability matters more than cleanliness. Both Anthropic's long-running harness (`feature_list.json`, progress log, `init.sh`, git) and OpenAI's agent-first repository (versioned execution plans with progress and decision logs) make this concrete: the artifact, not the window, is the system of record.

**Observability (O): step-level attribution is the prerequisite.** In a short run the failing step is still in the recent trace; but in a long run, it is buried thousands of decisions back, and only step-level attribution — the trace and decision-path graph — pins it. At long horizon attribution becomes the prerequisite for every other fix: without it you cannot tell whether a change to horizon reduction, context, or verification helped or merely moved the failure. The surface must also be machine-readable: OpenAI's agent-first setup, for example, gives Codex its own per-worktree logs, metrics, and traces so it can diagnose changes without a human relaying them. It ships no user-facing feature, which is why it gets deferred — and why deferring it silently caps every other layer.

**Verification (V): measure whether $r$ decays.** The comparison layer [06](https://cj9208.github.io/blog/ai_study/harness-engineering/the-comparator-trap-why-high-stakes-ai-fails/) covers how to judge a run; long horizon changes what must be measured. A single pass rate conflates a task that is merely longer with an agent that is wearing down; what matters is the per-step conditional success probability and whether it decays as the run progresses. Under a constant per-step rate the curve is fixed by $r^H$ (consecutive pass rates give the conditional rate directly: $r_{H+1} = P_{H+1}/P_H$), so a decay is a signal of degradation — one that separates a longer task from a decaying agent.

## 4. Synthesis: One Law, Two Levers, One Signal

Long horizon adds neither a new layer nor a new vocabulary — the seven ETCLOVG layers are the ones the series already named. What changes is which lever dominates and what must be measured: horizon reduction across E, T, L, and G becomes the exponential move, while reliability preservation across C, O, and V keeps $r$ from decaying and measures how well it does through the conditional success rate.

The seven layers in one view, with the lever each pulls:

| Layer (control role) | Short-horizon | Long-horizon shift | Lever |
| :--- | :--- | :--- | :--- |
| Execution sandbox (E · plant) | Isolates one worker | Isolates parallel workers, so the fan-out cannot cross-contaminate | lower $H$ (§2) |
| Tool interface (T · actuator) | Thin wrappers over commands | Action abstraction folds fragile steps into one atomic tool | lower $H$ (§2) |
| Lifecycle / orchestration (L · controller clock) | One loop at a time | Planner–worker fan-out with a gate at each seam | lower $H$ (§2) |
| Governance / guardrails (G · saturation limiter) | Blast radius bounded by the run being short | An early error is inherited downstream → guardrails must also contain, cutting the chain at run time | lower $H$ (§2) |
| Context / memory (C · state estimator) | External storage and reset-from-truth already standard | Interruptions discard the window outright → external truth moves from routine to the precondition for finishing | preserve $r$ (§3) |
| Observability (O · sensors) | Recent steps still in trace; easy to localize | The poisoned step is buried thousands of decisions back → step-level attribution becomes the prerequisite for every other fix | enables all |
| Verification / comparator (V · comparator) | A single pass rate | Per-step conditional success probability; watch whether it decays across the run | measure $r$ |

A short run can ship on a clean window and a good per-step rate. A long run cannot: the chain compounds, the window is discarded, and a single pass rate hides the decay. Lower the chain so fewer steps must all succeed, preserve $r$ by externalizing the state so it survives interruption, and report the conditional rate so decay is visible before collapse. The long-horizon delta is not another mechanism, but a shift of the governing variable from the single loop to the chain and its own degradation.

## Appendix A: Builder Checklist

A checklist distilled from the above:

1. **Lower the effective $H$ first.** Shorten the longest serial chain through action abstraction (one atomic tool instead of several fragile steps) and decomposition (fan independent work out into isolated workers).
2. **Contain failures at run time.** Verify at each seam before downstream consumes the output; roll back to the last green checkpoint, and compensate for side effects that cannot be undone.
3. **Make state durable.** Keep plans in strict JSON, progress in a concise log, and payloads on disk; rebuild fresh sessions from external truth instead of trusting the context window.
4. **Attribute failures to a step.** Maintain a trace that feeds a decision-path graph with step-level credit assignment; without it, fixes cannot be shown to work rather than move the failure.
5. **Measure conditional success probability, not just a pass rate.** Track the per-step conditional success probability and watch whether it decays across the trajectory; a single pass rate hides exactly that drop.

## Appendix B: Cross-Harness Comparison

The systems below place their emphasis differently, but the shape of the solution is the same. Where §4's table compares short against long horizon, this one compares systems against each other — same shape, different axis.

| Harness / System | Durable state & memory | Loop / session strategy | Context & tool control | Verification |
| :--- | :--- | :--- | :--- | :--- |
| **Anthropic initializer/worker** (Claude Agent SDK) | `feature_list.json`, progress log, `init.sh`, git | Initializer once, incremental worker in fresh sessions, one feature per shift | Reset with structured handoff; feature JSON blocks premature "done" | Self-verify against feature list; unit and browser automation tests |
| **Anthropic planner–generator–evaluator** (Claude Agent SDK) | Planner spec, sprint contracts, git | Planner once, generator in sprints (v1) or continuously (v2), independent evaluator | Automatic compaction (Opus 4.5+); negotiated "done" contracts | Separate evaluator with Playwright, hard-threshold criteria, bug reports |
| **OpenAI Codex** (agent-first repository) | Repository as system of record: `docs/`, execution plans with progress/decision logs, git | Single runs up to ~6 hours; agent opens and merges PRs, agent-to-agent review | `AGENTS.md` as map (~100 lines), progressive disclosure, per-worktree app and local observability stack | Custom linters and structural tests, Chrome DevTools validation, doc-gardening and cleanup agents |
| **Manus** | Filesystem as external memory, evolving `todo.md` | Long agent loop in a cloud VM sandbox | Append-only KV-cache-stable prefix, logit masking instead of removing tools, errors kept in context | Environment execution feedback; recitation keeps goals in recent attention |
| **LangChain Deep Agents** | Virtual filesystem (disk, sandbox, or store) plus `AGENTS.md` memory | Parent orchestrator with isolated subagents | Filesystem offloading, subagent context isolation, summarization/compaction | Single-report subagent handoff; middleware for permissions and human interrupts |

The differences are real but secondary. Anthropic's two harness generations concentrate on the shift-change loop and on separating generation from evaluation. OpenAI concentrates on turning the repository itself into durable, legible state with mechanical verification. Manus focuses on append-only prefixes, logit masking, and filesystem memory. Deep Agents focuses on subagent isolation.

## References

* Anthropic — *Effective harnesses for long-running agents*: https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents
* Anthropic — *Harness design for long-running application development*: https://www.anthropic.com/research/harness-design-long-running-apps
* Anthropic — *Building a C compiler with a team of parallel Claudes*: https://www.anthropic.com/research/building-c-compiler
* Anthropic — *Effective context engineering for AI agents*: https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents
* OpenAI — *Harness engineering: leveraging Codex in an agent-first world*: https://openai.com/index/harness-engineering/
* Manus — *Context Engineering for AI Agents: Lessons from Building Manus*: https://manus.im/blog/Context-Engineering-for-AI-Agents-Lessons-from-Building-Manus
* LangChain — *Deep Agents overview*: https://docs.langchain.com/oss/python/deepagents/overview
