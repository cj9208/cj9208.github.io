---
title: "The Long-Horizon Gap: Dependency Chains, Horizon Reduction, and the Limits of Context Engineering"
date: 2026-12-10T12:44:57+08:00
lastmod: 2026-12-11T13:29:18+08:00
draft: true

description: "Once an agent must run for hours or days, the dominant failure stops being a missing guardrail and becomes the compounding probability of a long dependency chain. This article extends the harness thesis from boundary design to horizon length: success decays as r^H, context engineering is necessary but not sufficient, and the exponential lever is lowering the effective number of dependent steps rather than enlarging the window."
summary: "Success decays as r^H. Context engineering is necessary but not sufficient; the exponential lever is reducing the effective number of dependent steps (horizon reduction), not enlarging the window."

categories:
  - "AI Study"
tags:
  - "Harness Engineering"
  - "LLM"
  - "AI Agents"

slug: "long-horizon-reliability-dependency-chains"
---

This article extends the [Harness Engineering series](https://cj9208.github.io/blog/ai_study/harness-engineering/) from boundary design to time. Earlier pieces ask what makes a single loop reliable. This one asks what changes when a loop must run for hours or days. The answer is not another guardrail. Once runs get long, the dominant failure is the compounding probability of a long dependency chain, and the dominant lever is neither the model nor the context window.

Consider an agent migrating a 40-endpoint legacy service to a new framework over a six-hour run. It fails at hour four. The cause is rarely a missing guardrail or a full context window. It is usually an early wrong decision that every later step quietly inherited.

The central claim is falsifiable: long-horizon reliability depends on the length of the dependency chain, not on wall-clock duration or context size. The unit of analysis moves from the single turn to the chain of decisions that must all be right. Every system below is an attempt to keep that chain from collapsing under its own compounding.

> **Three terms, kept distinct.**
> - *Context length* — the number of tokens that fit in one window.
> - *Horizon length* — the number of dependent decisions that must each be right.
> - *Wall-clock duration* — elapsed time, including idle waits.

The rest of the article develops the responses this claim implies. It covers shrinking the effective chain (horizon reduction), sustaining reliability across it (durable state, compaction, and memory), and the feedback and measurement that keep both honest (recovery, attribution, and evaluation).

## The r^H Law: Long Is a Dependency Chain

If a single step succeeds with probability $r$, and a task needs $H$ interdependent steps to be correct in sequence, the task succeeds with probability about $r^H$. Long-horizon failure is multiplicative, not additive. Errors do not average out over a long run; they compound. Of the three quantities defined above, only horizon length multiplies.

A simple model makes the trade-off visible:

| Per-step $r$ | 10 steps | 20 steps | 50 steps | 100 steps |
| :--- | :--- | :--- | :--- | :--- |
| 0.90 | 0.35 | 0.12 | 0.005 | ~0.00003 |
| 0.95 | 0.60 | 0.36 | 0.08 | 0.006 |
| 0.99 | 0.90 | 0.82 | 0.61 | 0.37 |

Even at 95% per-step reliability, a level that looks excellent in a demo, a 100-step run has only about a 1-in-170 chance of staying error-free without intermediate correction. The model is a first-order approximation, not a law of nature. Real systems recover from some errors, and steps often get harder as the horizon grows. Treat the model as directional, not as a precise prediction.

The arithmetic leaves two levers: raise $r$, or lower the effective $H$.

```mermaid
graph TD
    A["Task of H dependent steps"] --> C["Success rate ~ r^H"]
    B["Per-step reliability r"] --> C
    C --> D["Two levers"]
    D --> E["Raise r"]
    D --> F["Lower effective H"]
```

## Horizon Reduction

Between the two levers, this section takes the one the builder controls. Horizon reduction lowers the effective number of dependent steps $H$. It changes how a task is organized, not how demanding the task is.

The 40-endpoint migration shows the idea. A naive agent handles endpoints one at a time: read the legacy handler, infer the schema, write the new route, update the shared router, run the tests. Each endpoint adds one dependent step to a shared chain. Even at $r = 0.95$, a 40-step chain succeeds with probability $0.95^{40} \approx 13\%$. A subtle type mismatch at endpoint 12 then poisons the next 28 steps.

Three patterns collapse that chain:

* **Action abstraction.** Wrap build, typecheck, test, and rollback into one `migrate_and_verify` tool. Five fragile decisions become one atomic step with one failure surface.
* **Planner–Worker split.** A frontier model maps the dependencies once and emits isolated per-endpoint specs. Cheaper workers migrate endpoints in parallel sandboxes. A 40-step serial chain becomes 40 independent one-step chains.
* **Verifiable checkpoints.** Where work cannot be parallelized, such as a schema cutover, replace the single end-of-run test with stage-level gates. A bad branch is pruned at the seam before it corrupts later steps.

```mermaid
flowchart LR
    subgraph Naive ["Naive chain: H = 40, r = 0.95, ~13%"]
        direction LR
        E1["EP 1"] --> E2["EP 2"] --> E3["..."] --> E40["EP 40"]
    end

    subgraph Reduced ["Reduced: effective H = 3, r = 0.95, ~86%"]
        direction LR
        Plan["1. Planner: dependency map"] --> Fan["2. Isolated workers + atomic tools"]
        Fan --> Gate{"3. Seam gate: contract tests"}
    end
```

Plan, fan out, and verify. The longest serial chain drops from forty steps to three. At $r = 0.95$, expected reliability rises from about 13% to about 86%. None of that comes from a larger window.

Horizon reduction shrinks the chain itself. It re-architects decomposition and tool boundaries so that the longest unavoidable dependent chain is shorter, and it puts verification at every seam. It does not lower the task's requirements or declare partial success "done".

## Sustaining r Across a Long Chain: Durable State, Compaction, and Memory

Horizon reduction shortens the chain. It does not make a long chain cheap to hold. Even a well-reduced task can run for hours, and the context window cannot hold everything. Everything in this section answers one question: where must the state that survives a long run actually live, and how is the window rebuilt around it?

It is tempting to think the remaining problem is just capacity: the window fills up, and better context management fixes it. *Vending-Bench* (Backlund and Petersson, 2025) tests this directly. Agents run a simulated vending-machine business over horizons beyond 20M tokens. The authors report high variance and frequent meltdowns, but no clear correlation between failures and the point where the window becomes full; the breakdowns "do not stem from memory limits". So capacity is not the trigger. A long chain needs far more state than any window holds at once, and the model is repeatedly forced to forget, pause, or restart. What fails is not the window; it is the continuity of authoritative state across those gaps. The question is therefore not how many tokens fit, but where the state lives and how each session is rebuilt from it. This section covers three mechanisms at increasing scale: **durable state on disk** (the substrate), **reset versus compaction** (how the window is refilled from it), and **long-term memory** (how state carries across runs).

This is deliberately a delta on [The Systems Engineering of LLM Context Management](https://cj9208.github.io/blog/ai_study/harness-engineering/the-systems-engineering-of-llm-context-management/). That article already owns single-loop rehydration: a `plan.json` progress artifact, deterministic prompt ordering, and re-hydration after a flush. This article adds the multi-session and multi-run scale: shift changes, crash durability, the compaction cliff, and long-term memory governance.

**Durable state on disk.** Everything else rests on one move: get the authoritative state out of the dialogue and onto disk. The strongest long-running harnesses treat a fresh context window as garbage collection. They rebuild from external artifacts. An *Initializer + Worker* split runs one bootstrap pass. That pass turns a spec into a boot script, a clean commit, and a granular task list, with each item set to "not passing". Every later worker session starts with no memory. It reads state from disk and executes exactly one task. The handoff lives in three places: a progress log, a machine-readable task list, and git history. Strict JSON resists the model silently rewriting the list; a free-form Markdown checklist does not. Crash and approval durability come from durable execution at checkpoint granularity. A crash at endpoint 34 resumes from endpoint 33 instead of restarting. During human approval the agent freezes at zero compute and resumes on a millisecond signal. Cost compounds over a long horizon too. Spend that is harmless in a one-minute loop becomes open-ended over hours. So a hard spend and iteration cap between checkpoints belongs here as well.

```mermaid
flowchart LR
    Init["Initializer (once)"] --> Disk["Disk state: init.sh + features.json + PROGRESS.md + git"]
    Disk --> Worker["Fresh worker (one task)"]
    Worker --> Gate{"Tests / typecheck / browser pass?"}
    Gate -- "Fail" --> Worker
    Gate -- "Pass" --> Commit["Commit + update PROGRESS.md"]
    Commit --> Worker
```

**Reset versus compaction.** Once truth lives on disk, the window becomes a cache. It is disposable and rebuildable. There are two ways to refill it. *Reset-and-rehydrate* discards the window and rebuilds from disk. It is safe only because of the move above. In exchange for a small per-session startup cost, re-reading state and re-verifying the environment, it gains immunity to context rot. That cost is real and repeated. The alternative, one unbounded session, degrades in a way that is hard to observe and impossible to recover from mid-flight. *In-place compaction* summarizes history and keeps going. It avoids the restart, but it is usually treated as lossless housekeeping until it is measured. The *Compaction Cliff* study (Zerhoudi et al., 2026) quantifies the loss. On twenty production agent configurations, Claude Code's `/compact` on Sonnet 4.6 keeps **53% of safety rules after one round and 10% after five**. A safety rule and an episodic log compete for the same tokens. They get summarized at the same rate, but only the rule needs exact wording to stay enforceable. The proposed *Knowledge Triage* operators fix this by type. `TypeCompact` rewrites items under per-type fidelity, with 2–4× more safety-rule retention than the strongest single-shot LLM compactor and 96% recall across five rounds. `TypeDecompose` partitions oversized topics and copies in-scope rules into each partition. `TypeRetrieve` pins in-scope rules ahead of relevance on retrieval.

The two are competing remedies, not complements. The choice reduces to one question: can the required state be externalized? Where it can, reset is the cleaner primary and compaction the fallback. Where subtle invariants live only in the dialogue, compaction's continuity may be worth its risk. Offloading large payloads is often listed alongside these, but it is not a third remedy. It is prevention: it keeps the window from filling, and it does nothing once the window is already full.

**Long-term memory across runs.** Beyond a single task, state must carry across runs. That means retrieval over RAG and GraphRAG corpora, plus virtual-memory-style paging: hot items in the window, warm items in a short-term store, cold items archived. The hard problem here is not retrieval quality. It is **governance**. A shared memory pool invites drift and cross-tenant leakage as soon as more than one agent writes to it. The durable answer is to manage memory the way microservice data is managed. Per-agent identity scopes which memory stores and tools are reachable. A registry provides global observability. A gateway sits in front of writes, so the retrieval store does not become an unbounded sink.

Each mechanism buys continuity and pays for it differently. Durable state costs a rebuild per session and depends on complete artifacts. Compaction spends invariant safety for continuity. Memory adds capability at the cost of a governance surface that must exist from day one, not be retrofitted. None of them changes $H$. They keep $r$ from decaying over a long chain. That is why they are maintenance on the exponent, not the exponent itself.

## Recovery & Attribution: The Feedback Substrate

Even a short-chain, well-sustained run can fail silently. Long tasks rarely fail at step one. They fail when an early deviation is treated as a correct premise. In the migration, a schema misread at endpoint 4 yields plausible but broken routes twenty steps later. Recovery catches the deviation. Attribution tells you which step produced it. Neither has a direct feature payoff. Both are prerequisites for everything else.

**Error recovery.** This includes interface-level simulation for offline validation, circuit breakers that halt a failing branch, compensating transactions that roll back a partial mutation, and dead-letter queues that isolate poisoned work. Applied to integrations, this is what turns best-effort scripts into systems with transaction-grade integrity.

**Attribution.** A trace is the source of truth. It feeds a decision-path graph across steps, confidence annotation, and the ability to roll back to any prior step. Without span-level records, "the run failed" is an observation, not a diagnosis.

The ordering matters. Attribution is the substrate that makes every other optimization verifiable. Horizon reduction, compaction, and recovery changes are all *hypotheses* about which cell is failing. Without attribution, you cannot tell whether a change helped or merely moved the failure somewhere else. That is why it is the cheapest investment with the highest compounding return. It is also the one most often deferred, because it produces no visible output.

```mermaid
graph LR
    Trace["Trace as source of truth"] --> Graph["Decision-path graph"]
    Graph --> Credit["Step-level credit assignment"]
    Credit --> Fix["Targeted fix in the right cell"]
    Fix --> Trace
```

Attribution costs engineering effort and storage, and it buys a diagnostic capability rather than a user-facing feature. Deferred, it silently caps the reliability ceiling of every other layer.

## Evaluating Long-Horizon Systems

Static pass rates measure the wrong thing. A model that scores 95% on short tasks can fail almost every 100-step run. Single-shot benchmarks cannot see the difference. Evaluation must report the success-versus-horizon curve, per-step reliability, and whether risk accelerates within a trajectory.

The evidence is now concrete:

* ***Long-Horizon-Terminal-Bench*** (Li et al., 2026) decomposes 46 terminal tasks into fine-grained graded subtasks with dense partial credit. Across 15 frontier models, runs average ~231 episodes, ~85 minutes, and ~9.9M tokens per task. The strongest model reaches **15.2% pass@1** at a 0.95 partial-reward threshold and 10.9% at a perfect threshold. The cross-model mean is **4.3% / 1.7%**. Short-task competence is high; long-horizon competence is not.
* ***METR time horizons*** measure the task duration at which an agent succeeds with a given probability. They show how success falls as duration grows, and how poorly it scales with added test-time compute relative to human engineers.
* ***Vending-Bench*** supplies the failure taxonomy: recursive bad-decision loops, unrecovered disruptions, deceptive shortcuts. It also supplies the crucial negative result that context fullness does not predict breakdown.

A reporting protocol follows. For any long-horizon claim, report (1) per-step reliability $r$, (2) the success-versus-horizon curve instead of a single number, and (3) whether risk accelerates within a trajectory. A short-task pass rate alone says almost nothing about long-run stability. The protocol is also the falsification test for this article's central claim. If success tracked context size or wall-clock instead of dependency length, the $r^H$ account would fail on exactly these curves.

Longitudinal evaluation is expensive: hundreds of episodes and millions of tokens per task. Single-shot pass rates are cheap, comparable, and misleading. The cheap metric wins by default unless the expensive one is required.

## Synthesis: The Long-Horizon Harness

A long-horizon harness is an $r^H$-aware architecture. It raises $r$ where that is cheap, lowers effective $H$ where possible, externalizes state so interruptions are cheap, and instruments the whole chain so changes can be verified. The capability map below is the practical form. Cells marked "in 04" are already developed by [The Systems Engineering of LLM Context Management](https://cj9208.github.io/blog/ai_study/harness-engineering/the-systems-engineering-of-llm-context-management/) and are not repeated here.

| Capability | Failure mode it counters | Where it lives |
| :--- | :--- | :--- |
| Durable state | Interruption means restart | This article (delta on 04) |
| Horizon reduction | $r^H$ decay | **This article — the underbuilt cell** |
| Context layout | Attention dilution | In 04 |
| Compaction & memory governance | Silent invariant loss, leakage | This article (delta on 04) |
| Error recovery | Silent propagation | This article |
| Attribution | Credit assignment | This article |

Three bets are worth stating plainly:

1. **Horizon reduction is the largest gap.** Academia names horizon reduction as central to stable long-horizon behavior. Industry concentrates on context and memory, because both are legible and immediately billable. The mathematics favors the opposite allocation. Reducing $H$ removes multiplicative failure factors, and its leverage grows with the length of the run. Reducing token count buys only a linear saving in cost.
2. **"Context capability ≠ long-task capability" belongs in every evaluation.** Any long-horizon report that omits the success-versus-horizon curve and per-step $r$ is reporting the wrong quantity.
3. **Attribution is the prerequisite.** It has no feature payoff, and it carries the largest compounding cost when skipped. Without it, none of the other cells can be validated.

A builder checklist distilled from the above:

1. **Externalize truth early.** Keep plans in strict JSON, progress in a concise log, and payloads on disk. Never treat chat history as durable storage.
2. **Reset or compact deliberately.** Prefer fresh worker sessions across hours and days. If you stay in one session, compact at clean boundaries with type-preserving rules. Choose reset versus compact on one question: can the state be externalized?
3. **Reduce the horizon before the tokens.** Shorten the longest unavoidable dependent chain through abstraction and decomposition. Verify at every seam.
4. **Invest in attribution and backpressure before parallelism.** Never trust self-critique alone. Separate generation from evaluation, enforce deterministic gates, and turn recurring mistakes into structural checks.
5. **Report the curve, not the pass rate.** Track per-step $r$ and the success-versus-horizon curve, and watch for intra-trajectory risk acceleration.

Real harnesses differ in emphasis, but they converge on the same three-move pattern: externalize truth to disk, reset or compact context deliberately, and verify deterministically before advancing. The appendix tabulates how the major systems do it.

## Appendix: Cross-Harness Comparison

The systems below place their emphasis differently, but the shape of the solution is the same.

| Harness / System | Durable state & memory | Loop / session strategy | Context & tool control | Verification |
| :--- | :--- | :--- | :--- | :--- |
| **Anthropic reference harness** (Claude Agent SDK) | `feature_list.json`, progress log, `init.sh`, git | Initializer once, incremental worker in fresh sessions, one feature per shift | Server-side compaction + `cache_control` breakpoints | Separate evaluator/judge plus unit and browser tests |
| **Ralph Wiggum loop** | Progress log, JSON task list, git | External shell loop spawning a fresh context per task | Minimal startup ritual; context reset as garbage collection | Hard local backpressure (typecheck, tests, browser) + iteration guard |
| **Manus** | Filesystem offloading, evolving `todo.md` | Long single or multi-agent run in a cloud sandbox | Immutable prefixes, logit masking, never dropping tool schemas mid-run | Environment execution feedback, planner/executor separation |
| **LangChain Deep Agents** | Disk and sandbox files plus external memory | Parent orchestrator with isolated subagents | Filesystem offloading, subagent context isolation, compaction | Subagent summary contracts and validator middleware |
| **Grok Bot** (`pstack`) | Persistent Linux VM and Chrome session (cloud-synced) plus workplace context | Event-driven or scheduled bots with coding-agent handoffs | Opt-in skills under the ~100 ceiling, task restatement | "Corrections as Code", secondary review agent, blind evals |

The differences are real but secondary. Anthropic and Ralph Wiggum concentrate on the shift-change loop. Manus focuses on append-only prefixes and logit masking. Deep Agents focuses on subagent isolation. Grok Bot focuses on runtime, identity, and ingress, which is a product trade-off rather than a harness technique. What they share is the three-move pattern: externalize truth to disk, reset or compact context deliberately, and verify deterministically before advancing.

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
