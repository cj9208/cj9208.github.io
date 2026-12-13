---
title: "The r^H Law: Why Long-Horizon Reliability Is a Dependency-Chain Problem"
date: 2026-12-10T12:44:57+08:00
lastmod: 2026-12-13T14:57:31+08:00
draft: true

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

This article extends the [Harness Engineering series](https://cj9208.github.io/blog/ai_study/harness-engineering/) from boundary design to time. Earlier pieces ask what makes a single loop reliable. This one asks what changes when a loop must run for hours or days. The observation is that once runs get long, the dominant failure is the compounding probability of a long dependency chain, and the decisive variable is how many dependent steps a task forces to run in series.

The central claim is falsifiable: long-horizon reliability depends primarily on the length of that chain, not on wall-clock time or context size. The unit of analysis moves from the single turn to the chain of decisions that must all be right, and every system below is an attempt to keep that chain from collapsing under its own compounding.

The series reads the harness through one framework, laid out in [01](https://cj9208.github.io/blog/ai_study/harness-engineering/from-prompts-to-autopilot-why-harness-engineering-is-the-true-key-to-llm-reliability/): the **ETCLOVG** seven-layer taxonomy, mapped one-to-one onto a classic control loop — Execution environment (the plant), Tool interface (the actuator), Context and memory (the state estimator), Lifecycle and orchestration (the controller clock), Observability (the sensors), Verification (the comparator), and Governance (the saturation limiter). Later pieces deepen individual layers: [02](https://cj9208.github.io/blog/ai_study/harness-engineering/the-algorithm-of-compute-why-modern-agent-harnesses-focus-80-of-their-design-on-context-management/) and [04](https://cj9208.github.io/blog/ai_study/harness-engineering/the-systems-engineering-of-llm-context-management/) the Context layer, [03](https://cj9208.github.io/blog/ai_study/harness-engineering/beyond-the-echo-chamber-engineering-resilient-llm-agent-harnesses/) Lifecycle and deterministic guardrails, [06](https://cj9208.github.io/blog/ai_study/harness-engineering/the-comparator-trap-why-high-stakes-ai-fails/) the Verification comparator. This article takes the whole seven-layer map as given and asks a single question: when the horizon stretches to hours or days, which layers change, and how?

> **A running example.** An agent migrates a 50-endpoint legacy service to a new framework over a six-hour run. The same run can break in three distinct ways:
> - **Compounding (§2).** A wiring decision made wrong at endpoint 12 is silently inherited by every later step, so one early error poisons the next 38 endpoints.
> - **Lost continuity (§3).** The run crashes at endpoint 34. Without durable state it restarts from zero instead of resuming from 33.
> - **Silent drift (§3: attribution, containment).** A schema is misread at endpoint 4, but the broken routes only surface twenty steps later, and nothing in the trace says which step introduced the error.

The first is answered by reorganizing three layers (§2); the other two are deltas on the remaining four (§3). The $r^H$ arithmetic below shows where this compounding comes from.

## 1. The r^H Law: Long Is a Dependency Chain

If each step in a chain succeeds with probability $r$ given that the steps before it succeeded, a task of $H$ such dependent steps succeeds with probability about $r^H$. Long-horizon failure is multiplicative, not additive. Errors do not average out over a long run; they compound.

A simple model makes the trade-off visible:

| Per-step $r$ | 10 steps | 20 steps | 50 steps | 100 steps |
| :--- | :--- | :--- | :--- | :--- |
| 0.90 | 0.35 | 0.12 | 0.005 | ~0.00003 |
| 0.95 | 0.60 | 0.36 | 0.08 | 0.006 |
| 0.99 | 0.90 | 0.82 | 0.61 | 0.37 |

Even at 95% per-step reliability, a level that looks excellent in a demo, a 100-step run has only about a 1-in-170 chance of staying error-free without intermediate correction. Treat $r^H$ as illustrative and directional, not a precise prediction.

The arithmetic leaves exactly two levers, and they organize everything that follows: raise $r$, or lower the effective $H$. Raising $r$ comes from stronger models or from keeping $r$ from decaying across a long run; lowering $H$ comes from how the task is organized. Section 2 lowers $H$ by reorganizing three of the seven layers (E, T, L). Section 3 keeps $r$ from decaying and measures it across the other four (C, O, G, V). Section 4 collapses it onto a single closing claim.

## 2. Changing the Chain: Horizon Reduction

The compounding failure above is not really about the 50 endpoints. It is about the **serial dependency** between them: each decision becomes a premise for the next. The goal is to lower the effective $H$ by breaking that dependence up front — **horizon reduction**.

Horizon reduction lowers the number of dependent steps $H$ by changing how a task is organized, not how demanding it is; it is not satisfied by declaring partial success "done". The naive chain migrates endpoints one at a time, so each adds a dependent step; even at $r = 0.95$ a 50-step chain succeeds with probability $0.95^{50} \approx 8\%$.

In the ETCLOVG map, horizon reduction is not a new layer. It is what long horizon does to three of them — the **Tool interface (T)**, **Lifecycle and orchestration (L)**, and **Execution environment (E)** — turning each from a single-loop helper into chain-shortening machinery. Two common moves:

* **Action abstraction (T, fewer steps).** Wrap build, typecheck, test, and rollback into one `migrate_and_verify` tool. Five fragile decisions become one atomic step with one failure surface, and the Tool layer absorbs what would otherwise be five separate chances to fail.
* **Planner–Worker split (L + E, independent chains).** A frontier model maps the dependencies once and emits isolated per-endpoint specs; cheaper workers migrate endpoints in parallel sandboxes. Orchestration (L) fans the serial chain out, and the Execution environment (E) isolates each worker so one failure cannot reach another.

```mermaid
flowchart LR
    subgraph Naive ["Naive chain: H = 50, r = 0.95, ~8%"]
        direction LR
        E1["EP 1"] --> E2["EP 2"] --> E3["..."] --> E50["EP 50"]
    end

    subgraph Reduced ["Reduced: plan, fan out, gate at each seam"]
        direction LR
        Plan["1. Planner: dependency map"] --> Fan["2. Isolated workers + atomic tools"]
        Fan --> Gate{"3. Seam gate (§3)"}
    end
```

The illustration reframes the task into 50 isolated subtasks that can be tested independently and re-run until each passes, so the serial chain collapses to a 3-step backbone — reliability moves from $0.95^{50}$ toward $0.95^3$. That is the long-horizon change to E, T, and L: the same layers, doing new work on the chain's shape. The remaining four layers are not about the chain's shape but about keeping $r$ from decaying along it and seeing that it has — section 3.

## 3. What Long Horizon Changes in the Rest of the Stack

Section 2 covered E, T, and L, because horizon reduction is precisely the long-horizon change to the action side. The four remaining layers — Context (C), Observability (O), Governance (G), Verification (V) — do not reshape the chain. They change what the harness must guarantee so that $r$ holds across it, and so that you can tell when it does not. The table is the full seven-layer sweep in one view, the first three rows pointing back to §2; the paragraphs after it argue the four that follow.

| Layer (control role) | Short-horizon | Long-horizon shift | Lever |
| :--- | :--- | :--- | :--- |
| Execution sandbox (E · plant) | Isolates one worker | Isolates parallel workers, so the fan-out cannot cross-contaminate | lower $H$ (§2) |
| Tool interface (T · actuator) | Thin wrappers over commands | Action abstraction folds fragile steps into one atomic tool | lower $H$ (§2) |
| Lifecycle / orchestration (L · controller clock) | One loop at a time | Planner–worker fan-out with a gate at each seam | lower $H$ (§2) |
| Context / memory (C · state estimator) | External storage and reset-from-truth already standard | Interruptions discard the window outright → external truth moves from routine to the precondition for finishing | defend $r$ |
| Observability (O · sensors) | Last few steps still on screen; diagnosed by eye | The poisoned step is buried thousands of decisions back → step-level attribution becomes the prerequisite for every other fix | enables all |
| Governance / guardrails (G · saturation limiter) | Blast radius bounded by the run being short | An early error is inherited downstream → guardrails must also contain, cutting the chain at run time | lower $H$ |
| Verification / comparator (V · comparator) | A single pass rate | Per-step conditional success probability; watch whether it decays across the run | measure $r$ |

**Context management (C): from best practice to precondition.** Context management is already routine at short horizon — a plan in strict JSON, progress in a concise log, a reset-and-rehydrate loop. What long horizon changes is not the tooling but its necessity: the interruption rate rises, and the cost of losing the window rises with it. At the scale of hours or days, a run survives crashes, approval pauses, and shift changes, and each of those discards the window outright rather than letting it degrade, so state kept only in the dialogue is gone, not stale. That turns external storage from a best practice into the precondition for finishing the run: every fresh session is rebuilt from durable truth, reset is the default, and [04](https://cj9208.github.io/blog/ai_study/harness-engineering/the-systems-engineering-of-llm-context-management/) compaction survives only as the fallback for state that cannot be externalized. Type-aware summarizers claw back some of compaction's loss at the cost of one more component to maintain — a useful delta on [04](https://cj9208.github.io/blog/ai_study/harness-engineering/the-systems-engineering-of-llm-context-management/), but not a reason to keep the window alive. This defends $r$; it does not lower $H$.

**Observability (O): from diagnostic to prerequisite.** A short run can be diagnosed by eye — the last few steps are still on screen. Over hundreds of steps and millions of tokens, the step that poisoned the run is buried thousands of decisions back, and only a trace feeding a decision-path graph with step-level credit assignment pins it — the observability layer [01](https://cj9208.github.io/blog/ai_study/harness-engineering/from-prompts-to-autopilot-why-harness-engineering-is-the-true-key-to-llm-reliability/) already describes. What long horizon adds is that attribution stops being a diagnostic luxury and becomes the prerequisite for every other fix: without it you cannot tell whether a change to horizon reduction (§2), context management, or guardrails helped or merely moved the failure somewhere else. It costs engineering effort and storage and returns no user-facing feature, which is exactly why it gets deferred — and why deferring it silently caps the reliability ceiling of every other layer.

```mermaid
graph LR
    Trace["Trace as source of truth"] --> Graph["Decision-path graph"]
    Graph --> Credit["Step-level credit assignment"]
    Credit --> Fix["Targeted fix in the right cell"]
    Fix --> Trace
```

**Guardrails (G): from prevention to containment.** Once a bad step is located, containment stops it from propagating. At short horizon the blast radius is bounded simply by the run being short; at long horizon an early error is inherited by everything downstream, so containment is what keeps the endpoint-12 wiring mistake from poisoning the next 38 endpoints. The forms — seam gates, circuit breakers, compensating transactions, dead-letter queues, rollback to the last green checkpoint — are the Draft-Commit family [03](https://cj9208.github.io/blog/ai_study/harness-engineering/beyond-the-echo-chamber-engineering-resilient-llm-agent-harnesses/) owns. The new point is structural: containment is the run-time counterpart of §2's horizon reduction. It too lowers the effective number of dependent steps that must all succeed, but only after a trace reveals the bad step — which is why attribution comes first.

**Closed-loop comparison (V): from a pass rate to a conditional rate.** The comparison layer [06](https://cj9208.github.io/blog/ai_study/harness-engineering/the-comparator-trap-why-high-stakes-ai-fails/) already covers how to judge a run; long horizon changes what the judgement has to measure. A single pass rate is not enough, because it conflates a task that is merely longer with an agent that is wearing down. What matters is the per-step conditional success probability — whether it drops as the run progresses. Under a constant per-step rate the success curve is fixed by $r^H$, so a decaying rate is the signature of a long-running agent degrading rather than a longer task. That decay is the signal the series has not yet named, and the measurement every other fix depends on.

## 4. Synthesis: One Law, Two Levers, One Signal

Section 2 lowers $H$ by reorganizing E, T, and L; section 3 defends $r$ and measures it across C, O, G, and V. The whole article therefore reduces to a single testable claim: long horizon adds neither a new layer nor a new vocabulary — the seven are the ones the series already named — it changes which lever dominates, and adds one signal, the conditional success rate, that shows you which is happening.

A short run can ship on a clean window and a good per-step rate. A long run cannot: the chain compounds, the window is discarded, and a single pass rate hides the decay. Shorten the chain so fewer steps must all succeed, externalize the state so the chain survives interruption, and report the conditional rate so you can see the chain degrade before it collapses. That is the long-horizon delta: not another guardrail, but a shift of the governing variable from the single loop to the chain and its own degradation.

## Appendix A: Builder Checklist

A checklist distilled from the above:

1. **Reduce the horizon before the tokens.** Shorten the longest unavoidable dependent chain through abstraction and decomposition.
2. **Externalize truth early.** Keep plans in strict JSON, progress in a concise log, and payloads on disk. Never treat chat history as durable storage.
3. **Reset or compact deliberately.** Prefer fresh worker sessions across hours and days. If you stay in one session, compact at clean boundaries with type-preserving rules. Default to reset; fall back to compaction only when the state cannot be externalized.
4. **Invest in attribution and backpressure before parallelism.** Never trust self-critique alone. Separate generation from evaluation, enforce deterministic gates, and turn recurring mistakes into structural checks. Add rollback to the last green checkpoint so a failure cannot rebuild the chain.
5. **Report the conditional probability, not the pass rate.** Track the per-step conditional success probability and watch whether it decays within a trajectory; a single pass rate hides exactly that drop.

## Appendix B: Cross-Harness Comparison

The systems below place their emphasis differently, but the shape of the solution is the same. Where §3's table compares short against long horizon, this one compares systems against each other — same shape, different axis.

| Harness / System | Durable state & memory | Loop / session strategy | Context & tool control | Verification |
| :--- | :--- | :--- | :--- | :--- |
| **Anthropic reference harness** (Claude Agent SDK) | `feature_list.json`, progress log, `init.sh`, git | Initializer once, incremental worker in fresh sessions, one feature per shift | Server-side compaction + `cache_control` breakpoints | Separate evaluator/judge plus unit and browser tests |
| **Ralph Wiggum loop** | Progress log, JSON task list, git | External shell loop spawning a fresh context per task | Minimal startup ritual; context reset as garbage collection | Hard local backpressure (typecheck, tests, browser) + iteration guard |
| **Manus** | Filesystem offloading, evolving `todo.md` | Long single or multi-agent run in a cloud sandbox | Immutable prefixes, logit masking, never dropping tool schemas mid-run | Environment execution feedback, planner/executor separation |
| **LangChain Deep Agents** | Disk and sandbox files plus external memory | Parent orchestrator with isolated subagents | Filesystem offloading, subagent context isolation, compaction | Subagent summary contracts and validator middleware |
| **Grok Bot** (`pstack`) | Persistent Linux VM and Chrome session (cloud-synced) plus workplace context | Event-driven or scheduled bots with coding-agent handoffs | Opt-in skills under the ~100 ceiling, task restatement | "Corrections as Code", secondary review agent, blind evals |

The differences are real but secondary. Anthropic and Ralph Wiggum concentrate on the shift-change loop. Manus focuses on append-only prefixes and logit masking. Deep Agents focuses on subagent isolation. Grok Bot focuses on runtime, identity, and ingress, which is a product trade-off rather than a harness technique.

## References

* Anthropic — *Effective harnesses for long-running agents*: https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents
* Anthropic — *Harness design for long-running application development*: https://www.anthropic.com/engineering/harness-design-for-long-running-application-development
* Manus — *Context Engineering for AI Agents: Lessons from Building Manus*: https://manus.im/blog/Context-Engineering-for-AI-Agents-Lessons-from-Building-Manus
* Geoffrey Huntley — *Ralph Wiggum Technique*: https://ghuntley.com/ralph/
