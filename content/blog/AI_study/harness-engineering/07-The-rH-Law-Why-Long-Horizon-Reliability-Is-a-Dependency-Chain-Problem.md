---
title: "The r^H Law: Why Long-Horizon Reliability Is a Dependency-Chain Problem"
date: 2026-12-10T12:44:57+08:00
lastmod: 2026-12-13T01:10:00+08:00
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

This article extends the [Harness Engineering series](https://cj9208.github.io/blog/ai_study/harness-engineering/) from boundary design to time. Earlier pieces ask what makes a single loop reliable. This one asks what changes when a loop must run for hours or days. The answer is not another guardrail. Once runs get long, the dominant failure is the compounding probability of a long dependency chain, and the decisive variable is how many dependent steps a task forces to run in series.

The central claim is falsifiable: long-horizon reliability depends primarily on the length of that chain, not on wall-clock time or context size. The unit of analysis moves from the single turn to the chain of decisions that must all be right, and every system below is an attempt to keep that chain from collapsing under its own compounding.

> **A running example.** An agent migrates a 50-endpoint legacy service to a new framework over a six-hour run. The same run can break in three distinct ways, and §2–§4 take one each:
> - **Compounding (§2).** A wiring decision made wrong at endpoint 12 is silently inherited by every later step, so one early error poisons the next 38 endpoints.
> - **Lost continuity (§3).** The run crashes at endpoint 34. Without durable state it restarts from zero instead of resuming from 33.
> - **Silent drift (§4: locate, contain).** A schema is misread at endpoint 4, but the broken routes only surface twenty steps later, and nothing in the trace says which step introduced the error.

These map to three engineering responses: **change the chain**, **keep the state**, and **close the loop**. The $r^H$ arithmetic below shows where this compounding comes from.

## 1. The r^H Law: Long Is a Dependency Chain

If each step in a chain succeeds with probability $r$ given that the steps before it succeeded, a task of $H$ such dependent steps succeeds with probability about $r^H$. Long-horizon failure is multiplicative, not additive. Errors do not average out over a long run; they compound.

A simple model makes the trade-off visible:

| Per-step $r$ | 10 steps | 20 steps | 50 steps | 100 steps |
| :--- | :--- | :--- | :--- | :--- |
| 0.90 | 0.35 | 0.12 | 0.005 | ~0.00003 |
| 0.95 | 0.60 | 0.36 | 0.08 | 0.006 |
| 0.99 | 0.90 | 0.82 | 0.61 | 0.37 |

Even at 95% per-step reliability, a level that looks excellent in a demo, a 100-step run has only about a 1-in-170 chance of staying error-free without intermediate correction. Treat $r^H$ as illustrative and directional, not a precise prediction.

The arithmetic leaves two levers: raise $r$, or lower the effective $H$. Raising $r$ comes from stronger models or from keeping $r$ from decaying across a long run; lowering $H$ comes from how the task is organized. Section 2 shortens the chain, section 3 keeps $r$ from decaying, and section 4 closes the loop — locating, containing, and verifying failures.

## 2. Changing the Chain: Horizon Reduction

The compounding failure above is not really about the 50 endpoints. It is about the **serial dependency** between them: each decision becomes a premise for the next. The goal is to lower the effective $H$ by breaking that dependence up front — **horizon reduction**.

Horizon reduction lowers the number of dependent steps $H$ by changing how a task is organized, not how demanding it is; it is not satisfied by declaring partial success "done". The naive chain migrates endpoints one at a time, so each adds a dependent step; even at $r = 0.95$ a 50-step chain succeeds with probability $0.95^{50} \approx 8\%$.

Two common moves that shorten the chain:

* **Action abstraction** (fewer steps). Wrap build, typecheck, test, and rollback into one `migrate_and_verify` tool. Five fragile decisions become one atomic step with one failure surface.
* **Planner–Worker split** (independent chains). A frontier model maps the dependencies once and emits isolated per-endpoint specs. Cheaper workers migrate endpoints in parallel sandboxes.

```mermaid
flowchart LR
    subgraph Naive ["Naive chain: H = 50, r = 0.95, ~8%"]
        direction LR
        E1["EP 1"] --> E2["EP 2"] --> E3["..."] --> E50["EP 50"]
    end

    subgraph Reduced ["Reduced: plan, fan out, gate at each seam"]
        direction LR
        Plan["1. Planner: dependency map"] --> Fan["2. Isolated workers + atomic tools"]
        Fan --> Gate{"3. Seam gate (§4)"}
    end
```

The illustration reframes the task into 50 isolated subtasks that can be tested independently and re-run until each passes, so the serial chain collapses to a 3-step backbone — reliability moves from $0.95^{50}$ toward $0.95^3$.

## 3. Keeping the State: Maintaining r Across a Long Chain

Section 2 shortened the chain, but a long run still outlives a single context window. How to keep a window clean, why reset-and-rehydrate beats in-place compaction, and the compaction cliff itself are all owned by [04](https://cj9208.github.io/blog/ai_study/harness-engineering/the-systems-engineering-of-llm-context-management/); the mechanism is not re-derived here. What long horizon changes is the stakes. At the scale of hours or days, a run survives crashes, approval pauses, and shift changes — and each of those discards the window outright, so state kept only in the dialogue is lost rather than degraded. That turns external storage from a best practice into the precondition for finishing the run: every fresh session is rebuilt from durable truth, and compaction survives only as the fallback for state that cannot be externalized. Type-aware summarizers claw back some of compaction's loss at the cost of one more component to maintain — a useful delta on 04, but not a reason to keep the window alive.

## 4. Closing the Loop: The Long-Horizon Delta

Locate, contain, verify is the general runtime loop, and its mechanics are already owned elsewhere: trace and observability by [01](https://cj9208.github.io/blog/ai_study/harness-engineering/from-prompts-to-autopilot-why-harness-engineering-is-the-true-key-to-llm-reliability/), guardrails and rollback by [03](https://cj9208.github.io/blog/ai_study/harness-engineering/beyond-the-echo-chamber-engineering-resilient-llm-agent-harnesses/), closed-loop comparison by [06](https://cj9208.github.io/blog/ai_study/harness-engineering/the-comparator-trap-why-high-stakes-ai-fails/). None of it is re-derived here. What long horizon changes is not the loop but the stakes: the causal step moves out of view, a bad step's blast radius grows without bound, and a single pass rate stops measuring anything. This section records only that delta, and names the one signal that matters at long horizon.

**Attribution becomes a prerequisite.** A short run can be diagnosed by eye — the last few steps are still on screen. Over hundreds of steps and millions of tokens, the step that poisoned the run is buried thousands of decisions back, and only a trace feeding a decision-path graph with step-level credit assignment pins it — the observability layer [01] already describes. What long horizon adds is that attribution stops being a diagnostic luxury and becomes the prerequisite for every other fix: without it you cannot tell whether a change to horizon reduction (§2), durable state (§3), or containment helped or merely moved the failure somewhere else. It costs engineering effort and storage and returns no user-facing feature, which is exactly why it gets deferred — and why deferring it silently caps the reliability ceiling of every other layer.

```mermaid
graph LR
    Trace["Trace as source of truth"] --> Graph["Decision-path graph"]
    Graph --> Credit["Step-level credit assignment"]
    Credit --> Fix["Targeted fix in the right cell"]
    Fix --> Trace
```

**Containment bounds the blast radius.** Once a bad step is located, containment stops it from propagating. At short horizon the blast radius is bounded simply by the run being short; at long horizon an early error is inherited by everything downstream, so containment is what keeps the endpoint-12 wiring mistake from poisoning the next 38 endpoints. The forms — seam gates, circuit breakers, compensating transactions, dead-letter queues, rollback to the last green checkpoint — are the Draft-Commit family [03](https://cj9208.github.io/blog/ai_study/harness-engineering/beyond-the-echo-chamber-engineering-resilient-llm-agent-harnesses/) owns. The new point is structural: containment is the run-time counterpart of §2's horizon reduction. It too lowers the effective number of dependent steps that must all succeed, but only after a trace reveals the bad step.

**Evaluation is the real new contribution.** A single pass rate is not enough. What matters more is the per-step conditional success probability: whether that rate drops as the run progresses, which means the long-running agent is degrading rather than simply facing a longer task.

## 5. Synthesis: What Long Horizon Changes

Strip away the individual mechanisms and the article makes three deltas, each on a layer the earlier pieces already own:

* **The chain — shorten it, before and after failure.** Reliability is governed by the effective number of dependent steps, not by how long the run takes. §2 lowers that number statically by reorganizing the task; §4's containment lowers it at run time by rolling a bad step back to the last green checkpoint. Both pull the same lever.
* **The state — make it survive, not just clean.** The context layer already keeps a window clean; at long horizon that is the precondition, not the goal. Hours and days bring crashes, approval pauses, and shift changes, and each discards the window outright, so durable external storage is what lets the run finish at all.
* **The loop — watch the rate decay.** Locate, contain, verify already exist; what is new is the signal. Under a constant per-step rate the success curve is fixed, so the long-horizon question is whether that rate decays as the run goes on. If it does, the agent is wearing down, not merely facing a longer task — and that decay is the measurement every other fix depends on.

Shorten the chain so fewer steps must all succeed, externalize the state so the chain survives interruption, and measure the conditional success probability so you can see the chain degrade before it collapses. That is the long-horizon delta: not another guardrail, but a shift of the governing variable from the single loop to the chain and its own degradation.

## Appendix A: Builder Checklist

A checklist distilled from the above:

1. **Reduce the horizon before the tokens.** Shorten the longest unavoidable dependent chain through abstraction and decomposition.
2. **Externalize truth early.** Keep plans in strict JSON, progress in a concise log, and payloads on disk. Never treat chat history as durable storage.
3. **Reset or compact deliberately.** Prefer fresh worker sessions across hours and days. If you stay in one session, compact at clean boundaries with type-preserving rules. Default to reset; fall back to compaction only when the state cannot be externalized.
4. **Invest in attribution and backpressure before parallelism.** Never trust self-critique alone. Separate generation from evaluation, enforce deterministic gates, and turn recurring mistakes into structural checks. Add rollback to the last green checkpoint so a failure cannot rebuild the chain.
5. **Report the conditional probability, not the pass rate.** Track the per-step conditional success probability and watch whether it decays within a trajectory; a single pass rate hides exactly that drop.

## Appendix B: Cross-Harness Comparison

The systems below place their emphasis differently, but the shape of the solution is the same.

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
