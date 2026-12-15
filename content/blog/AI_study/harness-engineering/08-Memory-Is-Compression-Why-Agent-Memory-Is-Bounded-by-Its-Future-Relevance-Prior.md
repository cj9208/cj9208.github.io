---
title: "Memory Is Compression: Why Agent Memory Is Bounded by Its Future-Relevance Prior"
date: 2026-12-15T19:47:26+08:00
lastmod: 2026-12-15T22:42:18+08:00
draft: true

description: "Agent memory is not a storage problem. Under a bounded decision-time capacity, every memory system is a lossy compressor of an unbounded past, and its ceiling is set by the quality of its future-relevance prior. This article covers what to store, how to use it, and — last — what it takes to control it: rate-distortion, seven tensions, six design axes, and an appendix working through RecMem as an illustration rather than evidence."
summary: "Agent memory is lossy compression of an unbounded past into bounded decision-time state. Its ceiling is the accuracy of its future-relevance prior; what to store and how to read it are the main design problem, and deletion/audit is the control cost that arrives only once memory persists."

categories:
  - "AI Study"
tags:
  - "Harness Engineering"
  - "LLM"
  - "AI Agents"

slug: "memory-is-compression-future-relevance-prior"
---

The [Harness Engineering series](https://cj9208.github.io/blog/ai_study/harness-engineering/) treats the context window as the runtime's active memory. [02](https://cj9208.github.io/blog/ai_study/harness-engineering/the-algorithm-of-compute-why-modern-agent-harnesses-focus-80-of-their-design-on-context-management/), [04](https://cj9208.github.io/blog/ai_study/harness-engineering/the-systems-engineering-of-llm-context-management/), and [05](https://cj9208.github.io/blog/ai_study/harness-engineering/harness-as-os-reasonix/) cover how to keep that active state clean inside a single loop. [07](https://cj9208.github.io/blog/ai_study/harness-engineering/long-horizon-reliability-dependency-chains/) extends the argument to time and makes durable external state a precondition for finishing one long-running task: a plan file, a progress log, and git must survive a window reset. That is **within-run** durability.

This article addresses the layer those pieces leave implicit: memory that persists **across runs** — across sessions, requests, and tasks — and is read by future runs that were not present when it was written. Once a memory system outlives the run that created it, the governing question changes. It is no longer "can we keep the window clean?" but "what happens when a bounded state has to represent an unbounded past whose future queries are unknown?"

The thesis is structural. Agent memory is not a storage problem. It is a **lossy compression problem** whose ceiling is set by the quality of its future-relevance prior. What to store and how to use it are the main design problem; once memory persists, a third question follows — whether what was stored can be controlled. 

Section 1 derives the memory loop and its constraints from rate-distortion. Section 2 shows the seven tensions as the points where that loop binds, and section 3 turns the loop's components into six design axes and maps the existing families. Section 4 closes with two conclusions and the control constraint that persistence adds at the end. Appendix A works through RecMem — a fixed-capacity implicit memory for long-sequence recommendation — as an illustrative case at one extreme of the design space; it is there to make the axes concrete, not to carry the argument. Appendix B cross-checks the map against three compression families, timing consolidation, and existing taxonomies.

## 1. Why Memory Exists: The Memory Loop and Its Constraints

Consider an LLM-backed agent: a stateless decision engine called repeatedly over an unbounded, non-stationary stream, under bounded decision-time capacity, with a harness that must manufacture continuity. Three premises follow:

1. **The past is unbounded and cumulative.** Interactions, behavior, dialogue, and observations form a stream $X_{1:t}$ that grows without a hard ceiling and is not stationary: what is true of the source changes over time.
2. **Decision-time capacity is bounded.** A context window, a forward pass, a latency budget, and a memory footprint each impose a hard cap $C$ on what can be consulted at the moment of a decision.
3. **The decision engine is stateless between invocations.** The model's weights do not change during inference and an invocation carries no state from the previous one; a language model does not remember the previous session, and a recommender model does not recognize a user beyond the sequence it was handed. Continuity across requests is not free; it must be explicitly manufactured by the surrounding harness.

The gap between (1) and (2)–(3) is the whole reason memory systems exist. Memory is the interface between experience and bounded decision capacity:

> Memory = compress an unbounded past into a bounded state, then retrieve the relevant part when a decision is made. Its objective is not "remember more"; it is to minimize future decision loss under a bounded capacity.

Formalized as a rate-distortion code, the source is $X_{1:t}$ (premise 1), the rate cap is $C$ (premise 2), and the distortion is the downstream decision loss. The loop that connects them has four parts, each with its standing condition:

* **Write / encode $W: X^* \to S$, with $|S| \le C$.** Because the future query $q$ is unknown when $W$ runs, $W$ must embed a prediction of what future decisions will need — a future-relevance prior. $W$ runs repeatedly and recursively on new observations rather than re-encoding all of $X_{1:t}$ from scratch each time, so each lossy update becomes the input to the next.
* **Read / retrieve $R: (S, q) \to \text{context}$.** Reading is not free: $R$ also consumes tokens, latency, and compute.
* **Consumer of $S$.** The stored state must be legible to whoever reads it, a model or a human.
* **Control $K$ — delete, audit, roll back.** $K$ becomes part of the system only once $S$ persists across runs and is reused by later decisions.

The loop is therefore:

```mermaid
flowchart TD
    X["X<sub>1:t</sub>: historical stream"] -->|"W: write / compress"| S["S: bounded state"]
    S --> R["R: read / retrieve"]
    Q["q (future query)"] -.-> R
    R --> Ctx["context"] --> D["decision"]
    S -.->|"persists ⇒ control"| K["K: delete / audit / roll back"]
```

These conditions are not extra assumptions — they follow from the definition of cross-run memory — and each of the seven tensions in §2 is a place where one of them binds.

Three consequences follow directly.

- **Compression and prediction are dual.** Fitting a long past into a small state without losing decision quality is equivalent to capturing that past's generative structure. A good memory is, in this sense, a good world model (the intuition behind MDL and predictive coding). A memory trained end-to-end against downstream loss is therefore a learned rate-distortion code.
- **Context engineering and external memory are two points on the same knob.** One end does not compress: the full history goes into the window, fidelity is maximal, and the cost is quadratic attention and overflow. The other end compresses to the limit: a fixed slot budget, the cheapest possible read, and unavoidable loss. Everything in between allocates a capacity budget between high-fidelity recent state and lower-bit-rate archived state. A memory design is largely a choice of where to sit on that knob: how much raw recent state to keep and how much lower-bit-rate archived state to compress.
- **Two historical lineages are solving the same problem.** Cognitive and product memory asks how an assistant remembers who the user is across sessions — the stateless-invocation condition. Long-sequence modeling asks how a model handles tens of thousands of past interactions without an explosion in compute and memory — the unbounded-stream and bounded-capacity conditions. Both arrive at the same constraint: the information visible at decision time is bounded, while the past that ought to inform it is not. They are therefore not an analogy; they are two domains of one rate-distortion problem.

## 2. Seven Tensions: Where the Memory Loop Binds

Rate-distortion describes the ideal upper bound. The practical difficulty comes from seven tensions that are not a checklist: each is a point where the loop in §1 binds against a standing condition. They group naturally into **what is stored (T1–T4)**, **how it is used (T5–T6)**, and **control, which appears only with persistence (T7)**. The granularity is an analytical choice — T3 and T4 could be merged, as could T6 and T7 — but each entry is a real binding point.

| # | Where it binds | Tension | Why it is unavoidable | Typical failure mode |
| :--- | :--- | :--- | :--- | :--- |
| **T1** | W → S, $\lvert S\rvert \le C$ | **Capacity vs. fidelity** | A fixed capacity forces lossy compression; a smaller capacity raises the distortion floor. | Compress too hard and long-tail preferences vanish. |
| **T2** | W, with future query $q$ unknown | **Write time vs. read time** | Compression happens when the history is seen; the query happens in the future. | A wrong relevance prior hardens a transient state into a permanent "fact". |
| **T3** | W repeated, source non-stationary | **Stability vs. plasticity** | New behavior must enter without destroying old structure. | Too plastic overwrites old knowledge; too stable refuses to absorb new information. |
| **T4** | W iterated, each step lossy | **Recursive error accumulation** | When updates are iterative, each lossy step becomes the input to the next. | Errors compound without raising an alarm. |
| **T5** | R under a decision budget | **Fidelity vs. read cost** | Reading also costs tokens, latency, and compute even if everything was stored. | Retrieval misses the relevant part, or the read is too heavy and the context bloats. |
| **T6** | S → consumer (model or human) | **Explicit vs. implicit** | The compressed code must be readable by its downstream consumer. | A latent error or private fact is packed into an opaque vector that cannot be found or deleted. |
| **T7** | S persisted and reused across runs | **Persistence is a feedback loop with gain > 1** | A stateless system's mistake disappears next turn; a memory system's mistake is reused as a premise by every later decision. | Poisoning, cross-tenant leakage, or a deletion request that fails to remove derived copies. |

### What is stored: T1–T4

* **T1 — Capacity vs. fidelity.** A hard cap forces lossy compression; tightening the cap raises the distortion floor. The design choice is therefore not whether to lose information but *what* to lose: the distortion metric decides what is preserved and what vanishes (long-tail preferences are the usual casualty).
* **T2 — Write time vs. read time.** Compression happens before the future query is known, so the encoder must embed a prediction of what future decisions will need — a **future-relevance prior**. That prior sets the capability ceiling. The observable evolution follows it: hand-written rules (the recency × importance × relevance score of Generative Agents, arXiv:2304.03442) are a weak prior; model self-editing moves the judgment into the LLM at write time; learned write policies acquire it from data (MemAgent, arXiv:2507.02259; Mem-α, arXiv:2509.25911; AgeMem, arXiv:2601.01885); an end-to-end recurrent writer trains it directly into weights.
* **T3 — Stability vs. plasticity.** The source is non-stationary, so new behavior must enter without destroying old structure. Too much plasticity causes catastrophic overwriting; too little produces the "memory updated but behavior unchanged" gap reported for STALE (arXiv:2608.01619).
* **T4 — Recursive error accumulation.** When updates are iterative, each lossy step becomes the next step's input. A sufficient condition for bounded recursive state is that the single-step update contracts old error and has bounded per-step bias; without such a bound, errors can drift as the horizon grows.

### How it is used: T5–T6

* **T5 — Fidelity vs. read cost.** "Retrieve or compress" is one curve with different operating points: replay raw history for high fidelity at high cost, or read a compressed note for low fidelity at low cost. Use has a second half: a stored fact must actually alter the decision, and memory update can diverge from behavior update, so a retrieval hit is not the same as use.
* **T6 — Explicit vs. implicit.** The compressed code must be legible to its consumer. A code for a human must be explicit, auditable, editable, and deletable; a code only for a model can be an implicit vector — more compact and better aligned with the downstream loss, but human-unreadable and not deletable entry by entry. As representation becomes more efficient, audit and per-entry deletion become structurally harder.

### Control comes last: T7

**T7 — Persistence is a feedback loop with gain > 1.** A stateless system's mistake disappears next turn; a memory system's mistake is reused as a premise by every later decision. Compression also creates derived copies — summaries, embeddings, logs, profiles — while a deletion API usually covers only one layer. Memory and context poisoning is a named entry in the OWASP Agentic Top 10 (2026), ASI06; an audit of six mainstream memory systems found none passed more than 1.5% of deletion requests (Bemula, arXiv:2610.18052), and a lossy memory has been argued to be worse than an empty one (arXiv:2606.25449). Control is where the governance bill arrives — can the stored and used state be deleted, audited, rolled back? It is not memory's purpose, but it is the price of persistence.

**They cannot all be optimal at once; selecting a memory system is choosing which tensions to lose.**

## 3. The Design Space: Six Axes and Where the Families Sit

### From the loop to six axes

The six axes are the design freedoms of the same loop. Each component has a small number of independent choices; enumerating them yields six axes rather than an arbitrary list:

| Component | Axis | Options | Tension answered |
| :--- | :--- | :--- | :--- |
| State (S) | **A · Representation** (where memory lives) | external plaintext / in-context / activation latent space / weights or fast weights | T1, T6 |
| Write (W) | **B · Write policy** (who decides what to compress) | hand rules / model self-editing / learned policy (RL) / end-to-end trained operator | T2 |
| State (S) | **C · Capacity** (fixed or history-dependent) | fixed / linear growth / externally unbounded | T1, T4 |
| Write (W) | **D · Timing** (when compute is spent organizing) | online at write time / background consolidation (sleep-time, dreaming) / at read time | T2, T4 |
| Read (R) | **E · Read** (how memory is brought back) | full injection / retrieval hit / attention over fixed slots | T5 |
| Control (K) | **F · Control** (delete, audit, roll back; governance) | none / time decay / invalidation flag / versioning / provenance | T7 |

### The family map

| Family / representative | A Representation | B Write | C Capacity | D Timing | E Read | F Control | Concedes |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Full long context / no compression | in-context | none | grows to a cap | — | full injection | none | T5 (quadratic cost, overflow), T7 (hard to delete) |
| Truncation + retrieval (HSTU-Recent, Ret-HSTU, RAG, mem0) | external raw text + index | rule / learned retrieval | externally unbounded | read time | retrieval hit | item delete / TTL | T2 (a miss loses long-tail preference), T7 (many derived copies) |
| Segmented summary / iterative compaction (PHSTU, compaction) | text tokens | rule / LLM | linear growth | online | summary injection | overwrite only | still lossy once the cap binds; T4 drift |
| **Fixed-capacity implicit recurrence (SSM fast weights)** | **activation latent space** | **end-to-end operator** | **fixed** | **online** | **attention over fixed slots** | **none** | **T6 (unreadable), T7 (unauditable, undeletable)**, task-specific |
| External structured memory (Graphiti temporal graph, mem0 facts, Cognee) | plaintext facts + graph | LLM extraction | externally unbounded | online / read | hybrid retrieval | invalidation flag / validity windows | extraction cost; T7 still weak (invalidation is only a first step) |
| OS paging / agent self-managed (MemGPT/Letta, MemOS, MemoryOS) | plaintext blocks | model self-editing | tiered growth | online + sleep-time | paging / retrieval | time decay / snapshots | heavy; negative ROI in simple recall scenarios |
| File-as-memory (CLAUDE.md, Anthropic memory tool) | plaintext files | human / agent edits | unbounded | read | file read / progressive disclosure | git diff / manual review | no retrieval intelligence; contamination crosses sessions |
| Parametric / weights (Titans, Atlas) | weights / fast weights | learned (surprise gate + decay) | fixed | online | implicit in forward pass | none | T6, T7 (almost impossible to audit or delete per entry), catastrophic forgetting |
| Profile / slots (Memobase, Honcho) | schema slots | rules | fixed | read | slot lookup | SQL update / delete | narrow coverage: only records what someone already thought to record |

Background consolidation (dreaming) is not a separate family in this matrix; it is a cross-cutting action on the timing axis D, treated in Appendix B.

Families overlap at the edges, and production systems compose several of them. The right reading of the matrix is not "which row is best" but "**which tension is intolerable in my setting?**"

* **Latency- and cost-sensitive, model-internal memory.** When memory serves only the model's own downstream task, the fixed-capacity implicit corner is optimal.
* **Temporal questions.** A question such as "what was this rule last quarter?" requires the temporality of T3 and points to a bitemporal graph regardless of compression ratio.
* **Regulated, multi-tenant settings.** T7 becomes a hard constraint and structurally rules out latent vectors and parametric weights, because they cannot be deleted or audited entry by entry — a constraint on the choice, not the purpose of memory.

Appendix A instantiates one corner in detail as an illustration rather than evidence, and Appendix B cross-checks the map against three compression families, timing consolidation, and two existing taxonomies; the argument itself stands on the framing and comparison in §§1–3.

## 4. Synthesis: Two Conclusions and the Control Constraint

Two conclusions survive the design space:

* **The ceiling of a memory system is the accuracy of its future-relevance prior, not its compression algorithm.** Hand rules, self-editing, learned write policies, end-to-end training, and background consolidation all upgrade that prior; none of them upgrades storage.
* **Storing is not using.** The objective is downstream decision loss, not store size or recall alone: the right part must be retrieved at the right time, cheaply enough to use, and actually change the decision. Read path (E), timing (D), and the alignment between write-time compression and read-time access are first-class design choices.

Control comes last, but it is a hard constraint. Once state persists, recurses, and is reused, memory becomes a feedback system with gain greater than one: an error is not merely stored, it is inherited as a premise by later decisions. Deletability, auditability, and provenance therefore sit in a different objective function from latency and recall and cannot be traded against them — which is why context-engineering approaches that suffice for capacity and recall still yield to an independently auditable, deletable subsystem in regulated settings.

The practical rule follows the same order: start with what must be stored and how it will be read, then ask what control the setting demands. **If a tension is irrelevant, do not pay for it.** A cross-run memory system is a boundary system; reliability comes from what it stores, how it is read, who may write, and what must be deletable — not from how much it manages to store.



## Appendix A: Worked Example — RecMem

This appendix instantiates one corner of the design space on a single system. It is an illustration to make the axes concrete and to expose the bills that corner leaves, not evidence for the general claims in §§1–4. All numbers below are the source paper's setup and self-reported results on one dataset.

### Coordinates

RecMem occupies the fixed-capacity implicit corner:

| Axis | Value | Meaning |
| :--- | :--- | :--- |
| A · Representation | activation latent space | model-internal vector slots |
| B · Write policy | end-to-end trained recurrent operator | the writer is learned, not hand-written or self-edited |
| C · Capacity | fixed | 16 slots per user |
| D · Timing | online | update once per 200 interactions |
| E · Read | attention over slots + recent window | decoder reads only `[M; recent]` |
| F · Control | none | no per-entry provenance, deletion, or audit path |

It picks the cheapest, most implicit, least auditable option on nearly every axis. That choice buys its order-of-magnitude latency advantage and also predetermines its boundary.

### Problem instance and notation

Let $X_{1:t}$ be a user's interaction history. RecMem partitions it into:

* a **recent window** $R_N$: the latest $N=200$ raw events;
* an **archive prefix**: all earlier events, right-aligned into $K$ non-overlapping segments $E_1,\dots,E_K$ of at most $L$ events each.

The fixed memory state is a matrix $M \in \mathbb{R}^{16 \times d}$, where $d$ is the embedding width and 16 is the default slot count. Starting from $M_0 = 0$, a write/update operator folds each archive segment into the state:

$$M_k = \Phi_\theta(M_{k-1}, E_k), \qquad k = 1,\dots,K.$$

The decoder receives only the concatenation $[M_K; R_N]$: 16 slot positions plus $N=200$ recent events, for a fixed budget of $16 + N = 216$ tokens. Training minimizes the source's next-item prediction loss; the state itself is not a human-readable summary. The recurrence above is schematic — exact gating and projection equations live in the source — but the operator shape and its stability condition are what the framework uses.

The paper states three desiderata that must hold simultaneously; each maps to a tension in §2:

| Requirement | Formal condition (within the source's setup) | Tension |
| :--- | :--- | :--- |
| **Space invariance** | state size $16d$ and decoder input $16+N=216$ tokens are constant in $t$; decode cost independent of history length | T1, T5 |
| **Semantic fidelity** | compact state approaches the full-history model's predictive quality | T1, T2 |
| **Lifelong evolvability** | rolling updates remain bounded under accumulated recurrent error | T3, T4 |

### Mechanisms

| Difficulty | Mechanism | Property targeted |
| :--- | :--- | :--- |
| Compression and prediction are different tasks; fully shared parameters pull against each other, while separate backbones double parameters and lose shared sequence representation | **SplitTop-8/8/8 bifurcated encoder–decoder** (24 unique blocks, 16 active per path): 8 shared lower layers learn general behavioral dependencies; 8 encoder-top layers extract memory candidates (spectral normalization on the output projection); 8 decoder-top layers fuse memory with recent behavior | "Share low, split high": shared lower layers save parameters and reuse the sequence representation; split tops keep compression and prediction from interfering. Near-parameter controls in the evidence table below isolate the gain as the compression mechanism rather than parameter count. |
| Long-range extrapolation: trained on 1,200 steps, expected to run to 10,000 | **Per-segment local position indices** (each segment numbered from 0) | Avoids absolute-position out-of-range extrapolation; enables training at 1,200 and inference at 10,000 without retraining. |
| Writing candidate memory into the old state collapses the slots: standard attention-write, temperature-scaled attention-write, and NTM-style erase-write all collapse 16 slots to pairwise cosine similarity near 1.0 | **Slot-wise forget gate residual update**: compute an independent scalar gate per slot from the mean embedding of the current segment and broadcast a fused update (empty padded segments are skipped); large gates keep long-term stable preferences, small gates absorb recent change; project each slot onto a Euclidean ball of radius $\rho$ after each step | Gated residual preserves slot diversity; the norm projection prevents magnitude blow-up after many recurrent steps and targets T4. |
| Long-chain gradient oscillation | **Burn-in + rollout curriculum**: keep $K$ fixed; run early segments without gradients and detach to reach a realistic non-zero state; enable backprop on later segments; lengthen the rollout from 1 to 5 during training | Lets the model adapt to the real state distribution before learning gradients. |
| Training-time segment compression disagrees with inference-time whole-block reading | **Stream-consistency training**: from the preceding state, the last two segments take two paths — sequential step-by-step update versus a single packed update — and a KL term aligns the sequential branch against the stop-gradient packed branch | Aligns write-time compression with read-time access, reducing drift; paired with the recurrence bound above. |

### Recurrence and stability

For a perturbation $e_k$ between two runs of the recurrence, a **sufficient** condition for bounded state error is a contraction with bounded per-step bias:

$$e_{k+1} \le \rho e_k + b, \qquad 0 \le \rho < 1,\; b < \infty \;\Longrightarrow\; e_k \le \rho^k e_0 + \frac{b}{1-\rho} \le e_0 + \frac{b}{1-\rho}.$$

Without such a contraction bound, errors need not stay bounded as the horizon grows. The source derives a horizon-independent bound on state discrepancy between sequential and packed processing under contraction and approximate semigroup consistency; stream-consistency training aligns those two processing orders.

### Evidence

Unless noted, results are on **MerRec** (from Mercari, 5M+ users): training uses each user's first 1,200 events, evaluation covers 1,200–1,999, and extrapolation probes run to 10,000. All numbers are author-reported; Recall@10/200 is reported against the HSTU-1200 baseline unless stated otherwise.

| Question | Setting / metric | Observation | What it supports | What it does not establish |
| :--- | :--- | :--- | :--- | :--- |
| Does a 216-token state retain full-history quality? | Constant 216 vs. HSTU-1200 (1,200 tokens); Recall@10/200 | R@10: 42.36% vs. 48.18% (87.9%); R@200: 72.20% vs. 74.44% (97.0%) | A fixed-capacity latent state retains most measured predictive signal at a much smaller budget | Not superiority over all memory families; single dataset and author setup |
| Does it beat same-budget baselines? | Same 216-token budget; Recall@10/200 | Beats PHSTU by +9.62 pt R@10 and +11.10 pt R@200; beats HSTU-Recent-200 and Ret-HSTU-16 | Within this benchmark, the gain comes from the compression mechanism | Not a neutral cross-system comparison |
| Does the state use distant history? | Targets only in archive prefix, not recent 200; latest 20% / middle 60% / oldest 20% buckets; zeroing slots at history 2,000 | Bucket gains +4.576 / +2.353 / +1.188 pt R@10 (reported 95% CI [1.133, 1.241]); zeroing slots drops R@10 from 41.35% to 20.23% | Slots carry predictive signal from distant history | Not which facts are stored, nor that the state is interpretable or auditable |
| Does it extrapolate without retraining? | 6,422 fixed long-sequence users; up to 10,000 steps | All four metrics stay flat or rise slightly; e.g. R@200 69.867% → 70.379% | No capacity saturation or recurrent degradation within the tested horizon | Not beyond the tested 10,000-step horizon |
| What is the cost? | Single GPU, `bfloat16`, batch size 64, history 2,000; excludes data loading, network, remote storage | Hot latency 7.653 ms (8,363 users/s) vs. 106.613 ms for HSTU-1200; peak memory 1.585 GB (~1/4); 54× less persisted storage than PHSTU at history 2,000 | Order-of-magnitude read/latency and storage advantage in the controlled setup | Not end-to-end wall-clock or production cost |
| Do the mechanisms matter individually? | Near-parameter controls; slot-collapse ablation; curriculum ablation | Near-parameter controls 41.57%/42.06% R@10; slot-collapse ablation cosine 0.891; curriculum +1.83 pt R@50 | Specific design choices contribute under the authors' setup | No independent replication or cross-dataset confirmation |

### Scope and transfer

**What the case illustrates.** A fixed-capacity latent state trained end-to-end can preserve enough of a long history to stay near a full-history baseline while cutting read cost by an order of magnitude, by treating the future-relevance prior as the object being learned. The three desiderata are a reusable acceptance checklist for any fixed-capacity long-term memory.

**The control bill.** The 16 slots are meaningful only for the "next item" downstream loss; changing the task or the domain requires retraining. The state produces no human-readable profile and no portable memory asset across systems. An error, an expired fact, or private data compressed into those vectors has no per-entry provenance and no "delete the $k$-th memory" interface; the only options are retraining or discarding the state. In a regulated, multi-tenant, or audited setting this corner is ruled out regardless of latency. It is telling that RecMem's own stated future work — an explicit-implicit dual track pairing latent memory with explicit structured summaries, plus multimodal semantic fusion — aims precisely at the T6/T7 debt.

**What transfers.**

* The three requirements as an acceptance standard — space invariance, semantic fidelity, lifelong evolvability.
* The "keep recent raw, compress archived" capacity split, with an $N$-event recent window, fixed slots, and a constant decoder budget.
* Slot-wise forget gating plus norm projection as a reusable answer to slot collapse.
* Burn-in + rollout curriculum and stream-consistency training against long-chain gradients and the train/inference reading mismatch.
* Per-segment local positions for extrapolating past the training horizon without retraining.

**What does not transfer.** The **task-internal, model-internal code** is the moat. The 16 vectors are meaningful only for the downstream loss they were trained for; the method can be copied, but training a 16-slot state that does not collapse on a new domain requires that domain's data and training infrastructure. And the representation cannot settle T7: persistent reuse of a latent code without per-entry provenance or deletion is a structural liability wherever audit or privacy applies.

## Appendix B: Cross-family checks and boundary notes

These notes are cross-checks and boundary notes, not independent evidence for the framework.

### Three compressions, one problem

The families mapped in §3 differ in where the bounded code is written and who writes it. Under the loop in §1, they read as three points on the same rate-distortion curve:

| Family / representative | Compression locus | A Representation | B Writer | E Read |
| :--- | :--- | :--- | :--- | :--- |
| MemGPT / Letta (arXiv:2310.08560) | **token dimension**: context as paged RAM; the window is a working set, the rest is swapped to "disk" | in-context working set + external plaintext blocks | model self-editing | paging / retrieval |
| mem0 (arXiv:2504.19413) / Graphiti (arXiv:2501.13956) | **semantic dimension**: dialogue is extracted into facts and edges with validity periods | plaintext facts + bitemporal graph | LLM extraction | hybrid retrieval |
| Fixed-capacity latent recurrence (see Appendix A) | **activation dimension**: many events are folded recurrently into a fixed set of learned vector slots | activation latent space | end-to-end recurrent operator | attention over slots + recent window |

All three are subject to the same bounded decision-time capacity and future-relevance prior; they differ in compression locus and writer (axes A, B, E). Given the loop in §1, any new memory proposal can be placed by four questions, one per component:

* **State / representation (A):** Where is the compressed code written?
* **Write / timing (B, D):** Where does the future-relevance prior come from — hand rule, self-editing, or learning?
* **Read (E):** How is the stored state read at decision time?
* **Objective:** What is the distortion metric — retrieval recall, QA accuracy, or downstream loss?

What this check shows is that three representative families collapse onto one constraint. It does not rank them, prove optimality, or establish that more complex memory is necessary.

### Timing is orthogonal: dreaming

Timing (D) and representation (A) are independent coordinates: a system has both a place where state lives and a schedule for when compute reorganizes it. Background consolidation — sleep-time compute (arXiv:2504.13171) and related "dreaming" proposals — is `D = background`, not a new value on A. The same state can receive an online update or a background pass; conversely, background consolidation can act on plaintext or latent memory. Its essence is moving the organization of memory from the write-time instant to idle background compute, spending more compute to find a better compressed code or a more consistent summary.

Two boundary cautions follow:

* **Support equals the recorded trajectory.** Offline consolidation can only reorganize or rewrite what was already recorded; it cannot invent memories never seen (the replay-simulator limit noted for Dream-RSI, arXiv:2609.14858).
* **No automatic promotion without a gate.** Background reorganization should not be treated as an automatic promotion path for long-tail experience; consolidated state needs a verification step before it is trusted as a premise.

**Interpretation (analytical, not an experimental result).** A learned recurrent memory and background consolidation both spend extra compute to approach a better rate-distortion code — one at training time, baking the code into weights once; the other at inference time, recomputing for flexibility at continuing cost.

### Relation to existing taxonomies

The six axes are constraint-derived; existing surveys classify the field along different dimensions. They are complementary, not equivalent.

| Survey | Dimensions | Closest axes in this article | Not covered by the six axes |
| :--- | :--- | :--- | :--- |
| *Memory in the Age of AI Agents* (arXiv:2512.13564) | Forms: token-level / parametric / latent; Functions: factual / experiential / working; Dynamics: formation / evolution / retrieval | Forms ↔ A representation; Dynamics ↔ B/D/E (formation, evolution, retrieval) | Functions is a content-type dimension orthogonal to the six axes |
| *Memory for Autonomous LLM Agents* (arXiv:2603.07670) | write–manage–read loop; temporal scope; representational substrate; control policy; five mechanism families | substrate ↔ A/C; write/manage/read ↔ B/D/E; control policy ↔ B/F | temporal scope has no direct axis; only partly covered by C capacity and F time decay |

Both surveys ask what memory systems are and how existing work is organized; the six axes ask where the capacity-constrained loop binds and why design choices conflict. Neither substitutes for the other.

## References

* RecMem: Recurrent Memory Compression for Long-Sequence Generative Recommendation — arXiv:2611.17921, https://arxiv.org/abs/2611.17921
* MemGPT: Towards LLMs as Operating Systems — arXiv:2310.08560, https://arxiv.org/abs/2310.08560
* mem0: Building Production-Ready AI Agents with Scalable Long-Term Memory — arXiv:2504.19413, https://arxiv.org/abs/2504.19413
* Graphiti / Zep: A Temporal Knowledge Graph Architecture for Agent Memory — arXiv:2501.13956, https://arxiv.org/abs/2501.13956
* MemOS: A Memory OS for AI System — arXiv:2507.03724, https://arxiv.org/abs/2507.03724
* MemoryOS: Memory OS of AI Agent — arXiv:2506.06326, https://arxiv.org/abs/2506.06326
* Titans: Learning to Memorize at Test Time — arXiv:2501.00663, https://arxiv.org/abs/2501.00663
* Atlas — arXiv:2505.23735, https://arxiv.org/abs/2505.23735
* Generative Agents: Interactive Simulacra of Human Behavior — arXiv:2304.03442, https://arxiv.org/abs/2304.03442
* MemAgent — arXiv:2507.02259, https://arxiv.org/abs/2507.02259
* Mem-α — arXiv:2509.25911, https://arxiv.org/abs/2509.25911
* AgeMem — arXiv:2601.01885, https://arxiv.org/abs/2601.01885
* Sleep-time Compute — arXiv:2504.13171, https://arxiv.org/abs/2504.13171
* Dream-RSI — arXiv:2609.14858, https://arxiv.org/abs/2609.14858
* STALE (IPA gap) — arXiv:2608.01619, https://arxiv.org/abs/2608.01619
* Lossy memory vs. empty memory — arXiv:2606.25449, https://arxiv.org/abs/2606.25449
* Bemula (deletion-request audit) — arXiv:2610.18052, https://arxiv.org/abs/2610.18052
* Memory in the Age of AI Agents (Forms: token-level / parametric / latent; Functions: factual / experiential / working; Dynamics: formation / evolution / retrieval) — arXiv:2512.13564, https://arxiv.org/abs/2512.13564
* Memory for Autonomous LLM Agents: Mechanisms, Evaluation, and Emerging Frontiers — arXiv:2603.07670, https://arxiv.org/abs/2603.07670
* OWASP Agentic Top 10 (2026), ASI06 "Memory & Context Poisoning" — https://genai.owasp.org
* Anthropic — Effective context engineering for AI agents — https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents
* Manus — Context Engineering for AI Agents: Lessons from Building Manus — https://manus.im/blog/Context-Engineering-for-AI-Agents-Lessons-from-Building-Manus
