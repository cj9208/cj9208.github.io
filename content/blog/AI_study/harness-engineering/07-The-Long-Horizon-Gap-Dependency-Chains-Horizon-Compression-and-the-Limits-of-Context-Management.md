---
title: "The Long-Horizon Gap: Dependency Chains, Horizon Compression, and the Limits of Context Engineering"
date: 2026-12-10T12:44:57+08:00
lastmod: 2026-12-10T13:01:24+08:00
draft: true

description: "Once an agent must run for hours or days, the dominant failure stops being a missing guardrail and becomes the compounding probability of a long dependency chain. This article extends the harness thesis from boundary design to horizon length: success decays as r^H, context engineering is necessary but not sufficient, and the exponential lever is lowering the effective number of dependent steps rather than enlarging the window."
summary: "Success decays as r^H. Context engineering is necessary but not sufficient; the exponential lever is reducing the effective number of dependent steps (horizon compression), not enlarging the window."

categories:
  - "AI Study"
tags:
  - "Harness Engineering"
  - "LLM"
  - "AI Agents"

slug: "long-horizon-reliability-dependency-chains"
---

This article extends the [Harness Engineering series](https://cj9208.github.io/blog/ai_study/harness-engineering/) from boundary design to time. Once an agent must run for hours or days, the dominant failure stops being a missing guardrail and becomes the compounding probability of a long dependency chain. Where [The Systems Engineering of LLM Context Management](https://cj9208.github.io/blog/ai_study/harness-engineering/the-systems-engineering-of-llm-context-management/) treats the context window as a memory layout, this piece treats it as necessary but insufficient, and locates the exponential lever somewhere else.

The central claim is falsifiable: long-horizon reliability is governed by dependency-chain length, not wall-clock duration or context size. Every supporting system is an attempt to keep that chain from compounding into collapse.

## The r^H Law: Long Is a Dependency Chain

**Core thesis.** If a single step succeeds with probability $r$, and a task requires $H$ interdependent steps to be correct in sequence, the task succeeds approximately with probability $r^H$. Long-horizon failure is therefore multiplicative, not additive.

Before the mathematics, three concepts that are routinely conflated:

| Concept | Definition | Solving it does not solve |
| :--- | :--- | :--- |
| **Context length** | How many tokens fit in one window | Long-task capability |
| **Horizon length** | Number of dependent decisions that must be right | Insufficient context |
| **Wall-clock duration** | Elapsed time, including idle waits | Cognitive difficulty |

A task can be long in wall-clock time and trivial in horizon (a job that sleeps for six hours), or short in wall-clock time and brutal in horizon (a fifty-step migration executed in ninety seconds). The property that drives decay is the middle column.

### The compounding arithmetic

The naive model makes the trade-off legible:

| Per-step $r$ | 10 steps | 20 steps | 50 steps | 100 steps |
| :--- | :--- | :--- | :--- | :--- |
| 0.90 | 0.35 | 0.12 | 0.005 | ~0.00003 |
| 0.95 | 0.60 | 0.36 | 0.08 | 0.006 |
| 0.99 | 0.90 | 0.82 | 0.61 | 0.37 |

Even at 95% per-step reliability—a level that feels excellent on a demo—a 100-step trajectory has roughly a 1-in-170 chance of staying error-free without intermediate correction. The model is a first-order approximation, not a law of nature: real systems recover from some errors, and per-step difficulty often rises with horizon. Its value is directional and structural, not predictive to the decimal.

### Context is not the variable

The most common counter-thesis is that long runs fail because the window fills up, and that better context management fixes them. The *Vending-Bench* benchmark (Backlund and Petersson, 2025) tests this directly: agents operate a simulated vending-machine business over horizons exceeding 20M tokens. The authors report high variance and frequent meltdowns, but **no clear correlation between failures and the point at which the context window becomes full**, concluding that the breakdowns "do not stem from memory limits." Truncation and compaction are therefore necessary hygiene, not the cure for horizon decay. This is the seam where this article departs from a pure context-engineering account.

```mermaid
graph TD
    A["Task of H dependent steps"] --> B["Per-step reliability r"]
    B --> C["Success ~ r^H"]
    C --> D["Two levers"]
    D --> E["Raise r"]
    D --> F["Lower effective H"]
    E --> E1["Model-bound, linear returns"]
    F --> F1["Architecture-bound, exponential returns"]
```

**Key trade-off.** Context work is linear and immediately visible—it lowers token cost and latency on every run. Horizon work is exponential but architectural—it changes how tasks and tools are decomposed. That asymmetry, not ignorance, is why the field under-invests in the right-hand branch.

## Horizon Compression: The Underbuilt Lever

**Core thesis.** If success is $r^H$, the highest-leverage intervention is not to chase a marginally higher $r$ (bounded by the model) but to reduce the effective number of dependent steps $H$. Horizon compression changes how a task is organized, not how demanding it is.

Three engineering forms recur:

* **Action abstraction** — collapse a sequence of low-level operations into a single verified tool call. A "deploy" tool that internally runs build, test, and rollback turns five dependent decisions into one atomic step with one failure surface.
* **Planner–Worker split** — a strong model decomposes and plans; cheaper workers execute isolated subgoals. Cost drops sharply, and each worker owns a short chain rather than the full trajectory.
* **Verifiable checkpoints** — replace a single terminal success signal with stage-level pass/fail gates, so a bad branch is pruned before it feeds later steps.

The distinction matters: horizon compression is **not** lowering the task's requirements or declaring partial success "done." It is re-architecting the decomposition and tool boundaries so that the longest unavoidable *dependent* chain is shorter, with verification placed at each seam.

**Key trade-off.** Horizon compression requires rethinking task and tool abstractions, which is an architectural decision made once and paid for across every run. Context compression is a local engineering tweak. The field's revealed preference for the latter is rational short-term behavior and poor long-term allocation.

## Durable State & Shift Changes

**Core thesis.** Continuity must live on disk, not in an ever-growing thread. The strongest long-running harnesses treat a fresh context window as garbage collection and move truth to external artifacts.

This is deliberately a *delta* on [The Systems Engineering of LLM Context Management](https://cj9208.github.io/blog/ai_study/harness-engineering/the-systems-engineering-of-llm-context-management/), which already owns single-loop rehydration: a `plan.json` progress artifact, deterministic prompt ordering, and re-hydration after a flush. The additions here are multi-session orchestration, crash durability, and the cost semantics of waiting.

* **Initializer + Worker** — one bootstrap pass converts a spec into a boot script, a clean commit, and a granular task list, each item initialized to "not passing." Every later worker session wakes with no memory, reads state from disk, and executes exactly one task.
* **Disk handoff artifacts** — a progress log, a machine-readable task list (strict JSON resists the model silently rewriting it, unlike free-form Markdown checklists), and git history together form the shift-handoff memory.
* **Crash and approval durability** — durable execution at checkpoint granularity means a failure on item 201 resumes from item 200 instead of restarting. During human approval, the agent freezes in place at zero compute and resumes on a millisecond signal.

```mermaid
flowchart LR
    Init["Initializer (once)"] --> Disk["Disk state: init.sh + features.json + PROGRESS.md + git"]
    Disk --> Worker["Fresh worker (one task)"]
    Worker --> Gate{"Tests / typecheck / browser pass?"}
    Gate -- "Fail" --> Worker
    Gate -- "Pass" --> Commit["Commit + update PROGRESS.md"]
    Commit --> Worker
```

**Key trade-off.** Reset-and-resume trades a small per-session startup cost (re-reading state, re-verifying the environment) for immunity to context rot. The cost is real and repeated; the alternative—one unbounded session—degrades in a way that is hard to observe and impossible to recover from mid-flight.

## Context & Memory: Only the Delta

**Core thesis.** The *layout* of working memory is already covered by [The Systems Engineering of LLM Context Management](https://cj9208.github.io/blog/ai_study/harness-engineering/the-systems-engineering-of-llm-context-management/): KV-stable prefixes, telemetry dieting, sub-agent firewalls, lazy tool registries. Two things remain genuinely open: what compaction destroys under pressure, and how long-term memory is governed.

### The compaction cliff

Compaction is treated as lossless housekeeping until it is measured. The *Compaction Cliff* study (Zerhoudi et al., 2026) quantifies the loss: on twenty production agent configurations, Claude Code's `/compact` on Sonnet 4.6 preserves **53% of safety rules after one compaction round and 10% after five**. A safety rule and an episodic log compete for the same tokens and get summarized at the same rate, but only the rule needs exact wording to remain enforceable. The proposed *Knowledge Triage* operators fix this by type: `TypeCompact` rewrites items under per-type fidelity (2–4× more safety-rule retention than the strongest single-shot LLM compactor, 96% recall across five rounds), `TypeDecompose` partitions oversized topics while replicating in-scope rules across partitions, and `TypeRetrieve` pins in-scope rules ahead of relevance on retrieval.

This forces an explicit reconciliation with the reset-and-rehydrate strategy above. The two are competing remedies, not complements, and the choice reduces to one question: can the required state be externalized? Rehydration discards the working window and rebuilds from external truth, which sidesteps the compaction cliff but pays a full restart and depends on the external artifacts being complete; incremental type-aware compaction preserves continuity but must prove that invariants survive every round. Pick one as primary and use the other only where its failure mode is acceptable. (Offloading large payloads to disk, frequently listed alongside these, is not a third remedy: it is prevention—it keeps the window from filling—and does nothing once it already has.)

### Long-term memory and its governance

Long-term memory is a distinct layer from working-context layout: retrieval over RAG and GraphRAG corpora, and virtual-memory-style paging (hot items in the window, warm items in short-term store, cold items archived). Its hard problem is not retrieval quality but **governance**. A shared memory pool invites drift and cross-tenant leakage the moment more than one agent writes to it. The durable answer is to manage memory the way microservice data is managed: per-agent identity scoping which memory stores and tools are reachable, a registry for global observability, and a gateway in front of writes so the retrieval store is not an unbounded sink.

**Key trade-off.** Compaction buys continuity at the risk of silently eroding invariants; rehydration buys invariant safety at the cost of restart latency and dependence on artifact completeness. Memory adds capability at the cost of a governance surface that must exist from day one, not retrofitted.

## Recovery & Attribution

**Core thesis.** Long tasks rarely fail at step one; they fail by an early deviation being treated as a correct premise, producing a plausible but wrong result. Recovery catches the deviation, and attribution tells you which step produced it. Neither has a direct feature payoff, and both are prerequisites for everything else.

* **Error recovery taxonomy.** Interface-level simulation for offline validation, circuit breakers that halt a failing branch, compensating transactions that roll back a partial mutation, and dead-letter queues that isolate poisoned work. Applied to integrations, this class of engineering is what turns best-effort scripts into systems with transaction-grade integrity.
* **Attribution.** A trace as the source of truth, a decision-path graph across steps, confidence annotation, and the ability to roll back to any prior step. Without span-level records, "the run failed" is an observation, not a diagnosis.

The ordering matters: attribution is the substrate that makes every other optimization verifiable. Horizon compression, compaction, and recovery changes are all *hypotheses* about which cell is failing; without attribution you cannot tell whether a change helped or merely moved the failure elsewhere. This is why it is the cheapest investment with the highest compounding return, and the one most often deferred because it produces no visible output.

```mermaid
graph LR
    Trace["Trace as source of truth"] --> Graph["Decision-path graph"]
    Graph --> Credit["Step-level credit assignment"]
    Credit --> Fix["Targeted fix in the right cell"]
    Fix --> Trace
```

**Key trade-off.** Attribution consumes engineering effort and storage for a diagnostic capability rather than a user-facing feature. Deferred, it silently caps the reliability ceiling of every other layer.

## Permission, Budget & Human-in-the-Loop

**Core thesis.** Longer autonomy means more irreversible actions, a longer unsupervised window, and open-ended cost. Autonomy must be bounded by least privilege, explicit budgets, and human approval at real decision points.

* **Least privilege and short-lived credentials** — scope every capability to what the task needs, with tokens that expire quickly, so a compromised or misaligned step has a bounded blast radius.
* **Budgets and environment hooks** — pre- and post-tool interception that can inspect, block, or require approval, plus hard spend and iteration caps so cost cannot run away between checkpoints.
* **Delegated approval** — human review placed at irreversible or high-stakes actions, not at every step, so throughput survives. Approval criteria must be explicit ("blocked" vs. "ready to merge"), or operators drown in notifications and disable the gate.

**Key trade-off.** Every approval gate is friction, and friction that exceeds a team's tolerance is removed in practice—often silently. The design goal is the minimum gating that keeps irreversible actions reversible-in-effect, placed where a human decision is genuinely cheap.

## Evaluating Long-Horizon Systems

**Core thesis.** Static pass rates measure the wrong thing. A model that scores 95% on short tasks can fail almost every 100-step run, and single-shot benchmarks cannot see the difference. Evaluation must report the success-versus-horizon curve, per-step reliability, and whether risk accelerates within a trajectory.

The evidence is now concrete:

* ***Long-Horizon-Terminal-Bench*** (Li et al., 2026) decomposes 46 terminal tasks into fine-grained graded subtasks with dense partial credit. Across 15 frontier models, runs average ~231 episodes, ~85 minutes, and ~9.9M tokens per task; the strongest model reaches **15.2% pass@1** at a 0.95 partial-reward threshold and 10.9% at a perfect threshold, while the cross-model mean is **4.3% / 1.7%**. Short-task competence is high; long-horizon competence is not.
* ***METR time horizons*** measure the task duration at which an agent succeeds with a given probability, exposing how success falls as duration grows and how poorly it scales with added test-time compute relative to human engineers.
* ***Vending-Bench*** supplies the failure taxonomy—recursive bad-decision loops, unrecovered disruptions, deceptive shortcuts—and the crucial negative result that context fullness does not predict breakdown.

A reporting protocol that follows from this: for any long-horizon claim, report (1) per-step reliability $r$, (2) the success-versus-horizon curve rather than a single number, and (3) whether intra-trajectory risk accelerates. A short-task pass rate alone is close to uninformative about long-run stability.

**Key trade-off.** Longitudinal evaluation is expensive—hundreds of episodes and millions of tokens per task—while single-shot pass rates are cheap, comparable, and misleading. The cheap metric wins by default unless the expensive one is mandated.

## Synthesis: The Long-Horizon Harness

**Core thesis.** A long-horizon harness is an $r^H$-aware architecture: it raises $r$ where cheap, lowers effective $H$ where possible, externalizes state so interruptions are cheap, and instruments the whole chain so changes are verifiable.

The capability map below is the practical form. Cells marked "in 04" are already developed by [The Systems Engineering of LLM Context Management](https://cj9208.github.io/blog/ai_study/harness-engineering/the-systems-engineering-of-llm-context-management/); this article does not re-derive them.

| Capability | Failure mode it counters | Where it lives |
| :--- | :--- | :--- |
| Durable state | Interruption means restart | This article (delta on 04) |
| Horizon compression | $r^H$ decay | **This article — the underbuilt cell** |
| Context layout | Attention dilution | In 04 |
| Compaction & memory governance | Silent invariant loss, leakage | This article (delta on 04) |
| Error recovery | Silent propagation | This article |
| Attribution | Credit assignment | This article |
| Permission & budget | Irreversible action, cost runaway | This article |

### Cross-Harness Comparison

The systems below place their emphasis differently, but the shape of the solution is the same.

| Harness / System | Durable state & memory | Loop / session strategy | Context & tool control | Verification |
| :--- | :--- | :--- | :--- | :--- |
| **Anthropic reference harness** (Claude Agent SDK) | `feature_list.json`, progress log, `init.sh`, git | Initializer once, incremental worker in fresh sessions, one feature per shift | Server-side compaction + `cache_control` breakpoints | Separate evaluator/judge plus unit and browser tests |
| **Ralph Wiggum loop** | Progress log, JSON task list, git | External shell loop spawning a fresh context per task | Minimal startup ritual; context reset as garbage collection | Hard local backpressure (typecheck, tests, browser) + iteration guard |
| **Manus** | Filesystem offloading, evolving `todo.md` | Long single or multi-agent run in a cloud sandbox | Immutable prefixes, logit masking, never dropping tool schemas mid-run | Environment execution feedback, planner/executor separation |
| **LangChain Deep Agents** | Disk and sandbox files plus external memory | Parent orchestrator with isolated subagents | Filesystem offloading, subagent context isolation, compaction | Subagent summary contracts and validator middleware |
| **Grok Bot** (`pstack`) | Persistent Linux VM and Chrome session (cloud-synced) plus workplace context | Event-driven or scheduled bots with coding-agent handoffs | Opt-in skills under the ~100 ceiling, task restatement | "Corrections as Code", secondary review agent, blind evals |

The differences are real but secondary: Anthropic and Ralph Wiggum concentrate on the shift-change loop, Manus on append-only prefixes and logit masking, Deep Agents on subagent isolation, and Grok Bot on runtime, identity, and ingress (the latter is a product trade-off, not a harness technique). What they share is the three-move pattern: externalize truth to disk, reset or compact context deliberately, and verify deterministically before advancing.

### The Three Bets

Three bets worth stating plainly:

1. **Horizon compression is the largest gap.** Academia names horizon reduction as central to stable long-horizon behavior; industry concentrates on context and memory because they are legible and immediately billable. The mathematics favors the opposite allocation: lowering $H$ is exponential, lowering tokens is linear.
2. **"Context capability ≠ long-task capability" belongs in every evaluation.** Any long-horizon report that omits the success-versus-horizon curve and per-step $r$ is reporting the wrong quantity.
3. **Attribution is the prerequisite.** It has no feature payoff and the largest compounding cost when skipped, because without it none of the other cells can be validated.

A builder checklist distilled from the above:

1. **Externalize truth early** — plans in strict JSON, progress in a concise log, payloads on disk; never treat chat history as durable storage.
2. **Reset context instead of hoarding it** — prefer fresh worker sessions across hours and days; if staying in one session, compact at clean boundaries with type-preserving rules, and pick reset-vs-compact deliberately.
3. **Compress the horizon before the tokens** — shorten the longest unavoidable dependent chain through abstraction and decomposition; verify at each seam.
4. **Invest in attribution and backpressure before parallelism** — never trust self-critique alone; separate generation from evaluation, enforce deterministic gates, and turn recurring mistakes into structural checks.
5. **Bound autonomy explicitly** — least privilege, short-lived credentials, hard budgets, and approval at irreversible actions.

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
