---
title: "The r^H Law: Why Long-Horizon Reliability Is a Dependency-Chain Problem"
date: 2026-12-10T12:44:57+08:00
lastmod: 2026-12-12T22:15:31+08:00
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

Section 2 shortened the chain, but a long run still outlives a single context window — and a window held open for hours rots: as history grows, the model attends worse and $r$ decays, a failure mode [04](https://cj9208.github.io/blog/ai_study/harness-engineering/the-systems-engineering-of-llm-context-management/) covers in full. Long runs sharpen the point: measured in hours or days, they also hit crashes, approval pauses, and shift changes, each of which throws the window away outright. Long runs make external storage more urgent.

**Rebuild the window, don't compact it.** The window is not carried over between sessions; each fresh one is rebuilt from external storage by reset-and-rehydrate. Compaction is the tempting shortcut — keep one session alive and summarize its history — but it keeps the truth inside the dialogue, and summarization is lossy: `/compact` on Sonnet 4.6 kept 53% of safety rules after one round and 10% after five (Zerhoudi et al., 2026). Type-aware summarizers recover some of that loss, at the cost of a summarizer to maintain. So compaction is the fallback only when state cannot be externalized; wherever it can, reset beats it.

## 4. Closing the Loop: Locate, Contain, Verify

A short-chain, well-sustained run can still fail silently: a schema misread at endpoint 4 surfaces as broken routes twenty steps later, with no record of where it entered. And even once a failure is spotted, an early wrong step keeps propagating unless it is contained. One runtime loop handles both: **locate** the bad step, **contain** it (roll it back so it stops propagating), and **verify** the fix.

**Attribution (locate).** A trace is the source of truth. It feeds a decision-path graph across steps and step-level credit assignment, so a failure is pinned to the step that caused it.

```mermaid
graph LR
    Trace["Trace as source of truth"] --> Graph["Decision-path graph"]
    Graph --> Credit["Step-level credit assignment"]
    Credit --> Fix["Targeted fix in the right cell"]
    Fix --> Trace
```

**Containment.** Once a bad step is located, containment stops it from propagating. The general forms are seam gates, circuit breakers that halt a failing branch, compensating transactions that roll back a partial mutation, and dead-letter queues that isolate poisoned work. The endpoint-12 wiring error is the clean case: with no containment it is inherited by everything downstream, but attribution pins it and a rollback to the last green checkpoint contains it to a single step and re-runs it — which is what turns best-effort scripts into systems with transaction-grade integrity. Containment is the run-time counterpart of horizon reduction: it too lowers the effective $H$, but only after a trace reveals the bad step.

**Evaluation (verify).** Static pass rates measure the wrong thing. A model that scores 95% on short tasks can fail almost every 100-step run, and single-shot benchmarks cannot see the difference. Evaluation must report the success-versus-horizon curve, per-step reliability, and whether risk accelerates within a trajectory.

The evidence is now concrete:

* ***Long-Horizon-Terminal-Bench*** (Li et al., 2026) decomposes 46 terminal tasks into fine-grained graded subtasks with dense partial credit. Across 15 frontier models, runs average ~231 episodes, ~85 minutes, and ~9.9M tokens per task. The strongest model reaches **15.2% pass@1** at a 0.95 partial-reward threshold and 10.9% at a perfect threshold. The cross-model mean is **4.3% / 1.7%**. Short-task competence is high; long-horizon competence is not.
* ***METR time horizons*** measure the task duration at which an agent succeeds with a given probability. They show how success falls as duration grows, and how poorly it scales with added test-time compute relative to human engineers.
* ***Vending-Bench*** supplies the failure taxonomy: recursive bad-decision loops, unrecovered disruptions, deceptive shortcuts. It also supplies the crucial negative result that context fullness does not predict breakdown.

A reporting protocol follows. For any long-horizon claim, report (1) per-step reliability $r$, (2) the success-versus-horizon curve instead of a single number, and (3) whether risk accelerates within a trajectory. A short-task pass rate alone says almost nothing about long-run stability. The protocol is also the falsification test for this article's central claim. If success tracked context size or wall-clock instead of dependency length, the $r^H$ account would fail on exactly these curves.

Attribution costs engineering effort and storage, and it buys a diagnostic capability rather than a user-facing feature. Deferred, it silently caps the reliability ceiling of every layer. The ordering matters: without attribution you cannot tell whether a change to horizon reduction, compaction, or containment helped or merely moved the failure somewhere else. That is why it is the cheapest investment with the highest compounding return — and the one most often deferred, because it produces no visible output. Longitudinal evaluation is expensive for the same reason: hundreds of episodes and millions of tokens per task. Single-shot pass rates are cheap, comparable, and misleading. The cheap metric wins by default unless the expensive one is required.

## 5. Synthesis: The Long-Horizon Harness

The moves above assemble into a single architecture. The map below records what each part counters and where it lives:

| Capability | Failure mode it counters | Where it lives |
| :--- | :--- | :--- |
| Horizon reduction | $r^H$ compounding | **§2** |
| Durable state | Interruption means restart | §3 (delta on 04) |
| Compaction | Silent invariant loss | §3 (delta on 04) |
| Attribution & evaluation | Credit assignment, unfalsifiable claims | §4 |
| Containment & rollback | Silent propagation forward | §4 |

Real harnesses emphasize different rows (see Appendix B); none of them escapes the map.

## Appendix A: Builder Checklist

A checklist distilled from the above:

1. **Reduce the horizon before the tokens.** Shorten the longest unavoidable dependent chain through abstraction and decomposition.
2. **Externalize truth early.** Keep plans in strict JSON, progress in a concise log, and payloads on disk. Never treat chat history as durable storage.
3. **Reset or compact deliberately.** Prefer fresh worker sessions across hours and days. If you stay in one session, compact at clean boundaries with type-preserving rules. Default to reset; fall back to compaction only when the state cannot be externalized.
4. **Invest in attribution and backpressure before parallelism.** Never trust self-critique alone. Separate generation from evaluation, enforce deterministic gates, and turn recurring mistakes into structural checks. Add rollback to the last green checkpoint so a failure cannot rebuild the chain.
5. **Report the curve, not the pass rate.** Track per-step $r$ and the success-versus-horizon curve, and watch for intra-trajectory risk acceleration.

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
* Backlund and Petersson — *Vending-Bench: A Benchmark for Long-Term Coherence of Autonomous Agents* (2025): https://arxiv.org/abs/2502.15840
* Li et al. — *Long-Horizon-Terminal-Bench* (2026): https://arxiv.org/abs/2607.08964
* Zerhoudi, Mitrovic, and Granitzer — *The Compaction Cliff in Long-Running AI Agent Memory* (2026): https://arxiv.org/abs/2608.22752
* Yang et al. — *SkillOpt: Executive Strategy for Self-Evolving Agent Skills* (2026): https://arxiv.org/abs/2605.23904
* METR — *Measuring AI Ability to Complete Long Tasks*: https://metr.org/time-horizons/
