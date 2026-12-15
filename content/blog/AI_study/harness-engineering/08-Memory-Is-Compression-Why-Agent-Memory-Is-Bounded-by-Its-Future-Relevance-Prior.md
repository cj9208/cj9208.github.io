---
title: "Memory Is Compression: Why Agent Memory Is Bounded by Its Future-Relevance Prior"
date: 2026-12-15T19:47:26+08:00
lastmod: 2026-12-15T20:03:17+08:00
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

The thesis is structural. Agent memory is not a storage problem. It is a **lossy compression problem** whose ceiling is set by the quality of its future-relevance prior. What to store and how to use it are the main design problem; once memory persists, a third question follows — whether what was stored can be controlled. Section 1 derives that frame from rate-distortion. Section 2 names the seven tensions any memory system must pay for somewhere, and section 3 maps them onto six design axes, the existing families, and the common structure behind paging, extraction, and recurrent compression. Section 4 closes with two conclusions and the control constraint that persistence adds at the end. Section 5 lists open questions. Appendix A works through RecMem — a fixed-capacity implicit memory for long-sequence recommendation — as an illustrative case at one extreme of the design space; it is there to make the axes concrete, not to carry the argument.

## 1. Why Memory Exists: Unbounded Past, Bounded Capacity

Any system that acts on its past faces three facts at once:

1. **The past is unbounded and cumulative.** Interactions, behavior, dialogue, and observations form a stream $X_{1:t}$ that grows without a hard ceiling.
2. **Decision-time capacity is bounded.** A context window, a forward pass, a latency budget, and a memory footprint each impose a hard cap $C$ on what can be consulted at the moment of a decision.
3. **The system is stateless between decisions by default.** A language model does not remember the previous session; a recommender does not recognize a user beyond the sequence it was handed. Continuity across requests is not free; it must be explicitly manufactured.

The gap between (1) and (2)–(3) is the whole reason memory systems exist. Memory is the interface between experience and bounded decision capacity:

> Memory = compress an unbounded past into a bounded state, then retrieve the relevant part when a decision is made. Its objective is not "remember more"; it is to minimize future decision loss under a bounded capacity.

Formalized, that is a rate-distortion code. The source is the historical stream $X_{1:t}$; the rate cap is the decision-time capacity $C$ (tokens, slots, or latent dimensions); the distortion is the downstream loss (next-item negative log-likelihood, answer accuracy, Recall@k). A memory system is an encoder $E: X^* \to M$ with $|M| \le C$ and a reader $R: (M, q) \to \text{context}$, chosen so that $E[R]$ minimizes downstream distortion at that rate:

```mermaid
flowchart LR
    X["Unbounded past X₁:ₜ"] --> E["Encoder E<br/>(future-relevance prior encoded)"]
    E -->|"rate ≤ C"| M["Bounded memory state M"]
    Q["Future query q"] --> R["Reader R"]
    M --> R
    R --> Ctx["Decision context"]
    Ctx --> D["Downstream decision"]
    D -.->|"new interaction / outcome"| X
    D -.->|"summaries, vectors, profiles"| M
```

Three consequences follow directly.

- **Compression and prediction are dual.** Fitting a long past into a small state without losing decision quality is equivalent to capturing that past's generative structure. A good memory is, in this sense, a good world model (the intuition behind MDL and predictive coding). RecMem trains its compressed state directly against a downstream prediction loss, which makes it the cleanest example of a learned rate-distortion code.
- **Context engineering and external memory are two points on the same knob.** One end does not compress: the full history goes into the window, fidelity is maximal, and the cost is quadratic attention and overflow. The other end compresses to the limit: a fixed slot budget, the cheapest possible read, and unavoidable loss. Everything in between allocates a capacity budget between high-fidelity recent state and lower-bit-rate archived state. RecMem's "keep the recent window raw, compress the archive prefix into 16 slots" is an explicit setting of that knob.
- **Two historical lineages are solving the same problem.** Cognitive and product memory asks how an assistant remembers who the user is across sessions — fact (3), statelessness. Long-sequence modeling asks how a recommender handles tens of thousands of past interactions without an explosion in compute and memory — facts (1) and (2), capacity. Both arrive at the same constraint: the information visible at decision time is bounded, while the past that ought to inform it is not. Putting MemGPT and RecMem on the same map is therefore not an analogy; they are two domains of one rate-distortion problem.

## 2. The Seven Tensions No Memory System Escapes

Rate-distortion describes the ideal upper bound. What makes memory hard in practice is seven tensions that each scheme has to absorb somewhere. Every scheme either pays for them or converts them into a different cost.

| # | Tension | Why it is unavoidable | Typical failure mode |
| :--- | :--- | :--- | :--- |
| **T1** | **Capacity vs. fidelity** | A fixed capacity forces lossy compression; a smaller capacity raises the distortion floor. | Compress too hard and long-tail preferences vanish. |
| **T2** | **Write time vs. read time** | Compression happens when the history is seen; the query happens in the future. | A wrong relevance prior hardens a transient state into a permanent "fact". |
| **T3** | **Stability vs. plasticity** | The source is non-stationary: new behavior must enter without destroying old structure. | Too plastic overwrites old knowledge; too stable refuses to absorb new information. |
| **T4** | **Recursive error accumulation** | When updates are iterative, each lossy step becomes the input to the next. | Errors compound without raising an alarm. |
| **T5** | **Fidelity vs. read cost** | Reading also costs tokens, latency, and compute even if everything was stored. | Retrieval misses the relevant part, or the read is too heavy and the context bloats. |
| **T6** | **Explicit vs. implicit** | The compressed code must be readable by its downstream consumer: a human or a model. | A latent error or private fact is packed into an opaque vector that cannot be found or deleted. |
| **T7** | **Persistence is a feedback loop with gain > 1** | A stateless system's mistake disappears next turn; a memory system's mistake is reused as a premise by every later decision. | Poisoning, cross-tenant leakage, or a deletion request that fails to remove derived copies. |

The seven split along the question they answer: **T1–T4 govern what is stored**, **T5–T6 govern how it is read and used**, and **T7 is control**, which comes due only once memory persists. T2 is the deepest of the storage tensions: compression happens before the future query is known, so the encoder must embed a prediction of what future decisions will need. The capability ceiling of a memory system is therefore roughly the accuracy of that **future-relevance prior**. The observed evolution tracks this directly: hand-written rules (the recency × importance × relevance score of Generative Agents, arXiv:2304.03442) are a weak prior; model self-editing moves the prior to the LLM's judgment at write time; learned write policies use reinforcement learning to acquire the prior from data (MemAgent, arXiv:2507.02259; Mem-α, arXiv:2509.25911; AgeMem, arXiv:2601.01885); RecMem's end-to-end recurrent operator trains the prior directly into weights. T4 adds a dynamical condition: recursive updates remain bounded only if the single-step update contracts old error and has bounded per-step bias; otherwise the state drifts as the horizon grows. T3 is the same two-sided problem in continual learning terms — too much plasticity causes catastrophic overwriting, too little produces the "memory updated but behavior unchanged" gap reported for STALE (arXiv:2608.01619).

**T5–T6 are the engineering of use.** T5 is not a separate dimension from compression: "retrieve or compress" is one curve with different operating points — replay the raw history for high fidelity at high cost, or read a compressed note for low fidelity at low cost. Use has a second half: a stored fact must actually alter the decision, and memory update and behavior update can diverge, so a retrieval hit is not the same as use. T6 binds representation to its consumer and its control. A code meant for a human must be explicit, auditable, editable, and deletable. A code meant only for a model can be an implicit vector: more compact and better aligned with the downstream loss, but human-unreadable and not deletable entry by entry. As representation becomes more efficient, audit and per-entry deletion become structurally harder.

**T7 is control, and it comes last.** It enters only after the storage and use questions are settled: a stateless system's mistake disappears next turn, while a memory system's mistake is reused as a premise by every later decision (gain > 1). Compression also creates derived copies — summaries, embeddings, logs, profiles — while a deletion API usually covers only one layer. Memory and context poisoning is now a named entry in the OWASP Agentic Top 10 (2026), ASI06; an audit of six mainstream memory systems found none passed more than 1.5% of deletion requests (Bemula, arXiv:2610.18052), and a lossy memory has been argued to be worse than an empty one (arXiv:2606.25449). Control is where the governance bill arrives: can the stored and used state be deleted, audited, and rolled back? It is not memory's purpose, but it is the price of persistence.

The practical upshot is compact: T1–T4 are the physics of what is stored, T5–T6 are the engineering of how it is used, and T7 is the control cost of persistence. **They cannot all be optimal at once; selecting a memory system is choosing which tensions to lose.**

## 3. The Design Space: Six Axes and Where the Families Sit

The seven tensions project onto six tunable axes. The first four follow the representation / controller / timing / governance frame common to recent memory surveys, extended with capacity and read so that model-internal memories such as RecMem fit the same map. The taxonomy also has upstream surveys to compare against: *Memory in the Age of AI Agents* (arXiv:2512.13564) uses Forms × Functions × Dynamics, and the write–manage–read formulation in arXiv:2603.07670 uses time scope, representational substrate, and control policy.

| Axis | Options | Tension answered |
| :--- | :--- | :--- |
| **A · Representation** (where memory lives) | external plaintext / in-context / activation latent space / weights or fast weights | T1, T6 |
| **B · Write policy** (who decides what to compress) | hand rules / model self-editing / learned policy (RL) / end-to-end trained operator | T2 |
| **C · Capacity** (fixed or history-dependent) | fixed / linear growth / externally unbounded | T1, T4 |
| **D · Timing** (when compute is spent organizing) | online at write time / background consolidation (sleep-time, dreaming) / at read time | T2, T4 |
| **E · Read** (how memory is brought back) | full injection / retrieval hit / attention over fixed slots | T5 |
| **F · Control** (delete, audit, roll back; governance) | none / time decay / invalidation flag / versioning / provenance | T7 |

RecMem occupies one corner of this space: `A = activation latent space` (model-internal vector slots), `B = end-to-end trained recurrent operator`, `C = fixed` (16 slots), `D = online` (update once per 200 interactions), `E = attention over the 16 slots plus the recent window`, `F = none`. It picks the cheapest, most implicit, least auditable option on nearly every axis. That choice buys its order-of-magnitude latency advantage and also predetermines its boundary.

### The family matrix

| Family / representative | A Representation | B Write | C Capacity | D Timing | Main bet | Concedes |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Full long context / no compression | in-context | none | grows to a cap | — | avoids T1 | T5 (quadratic cost, overflow), T7 (unstructured, hard to delete) |
| Truncation + retrieval (HSTU-Recent, Ret-HSTU, RAG, mem0) | external raw text + index | rule / learned retrieval | externally unbounded | read time | T1, T5 | T2 (a miss loses long-tail preference), T7 (many derived copies) |
| Segmented summary / iterative compaction (PHSTU, compaction) | text tokens | rule / LLM | linear growth | online | T1 | still lossy once the cap binds; T4 drift |
| **Fixed-capacity implicit recurrence (RecMem, SSM fast weights)** | **activation latent space** | **end-to-end operator** | **fixed** | **online** | **T1/T3/T4/T5** | **T6 (unreadable), T7 (unauditable, undeletable)**, task-specific |
| External structured memory (Graphiti temporal graph, mem0 facts, Cognee) | plaintext facts + graph | LLM extraction | externally unbounded | online / read | T2, T3 (temporality) | extraction cost; T7 still weak (invalidation is only a first step) |
| OS paging / agent self-managed (MemGPT/Letta, MemOS, MemoryOS) | plaintext blocks | model self-editing | tiered growth | online + sleep-time | T1 | heavy; negative ROI in simple recall scenarios |
| File-as-memory (CLAUDE.md, Anthropic memory tool) | plaintext files | human / agent edits | unbounded | read | T1, T6 | no retrieval intelligence; contamination crosses sessions |
| Parametric / weights (Titans, Atlas) | weights / fast weights | learned (surprise gate + decay) | fixed | online | T1, T3 | T6, T7 (almost impossible to audit or delete per entry), catastrophic forgetting |
| Offline consolidation / dreaming (sleep-time compute) | orthogonal to representation | background re-inference / rewrite | — | **background** | T2, T4 | background compute, eventual consistency, can consolidate a mistake |
| Profile / slots (Memobase, Honcho) | schema slots | rules | fixed | read | T7 (deletion downgraded to SQL) | narrow coverage: only records what someone already thought to record |

Families overlap at the edges, and production systems compose several of them. The right reading of the matrix is not "which row is best" but "**which tension is intolerable in my setting?**" Start with what the task must store and how memory will be read: a latency- and cost-sensitive setting whose memory serves only the model's own downstream task makes RecMem's corner optimal, while a question such as "what was this rule last quarter?" requires the temporality of T3 and points to a bitemporal graph regardless of compression ratio. A regulated, multi-tenant deployment then raises T7 to a hard constraint and structurally rules out latent vectors and parametric weights, because they cannot be deleted or audited entry by entry — but that is a constraint on the choice, not the purpose of memory. Appendix A instantiates one corner in detail as an illustration rather than evidence; the argument itself stands on the framing and comparison in §§1–3.

### Three compressions, one problem

RecMem is not an outlier. It and the agent-memory families are projections of the same problem, differing only in **where the code is written and who writes it** (axes A and B), under the same rate-distortion constraint:

| System family | Representation | Where the compression happens |
| :--- | :--- | :--- |
| MemGPT / Letta (arXiv:2310.08560) | plaintext blocks in context and external storage | **token dimension**: context as paged RAM; the window is a working set, the rest is swapped to "disk" |
| mem0 (arXiv:2504.19413) / Graphiti (arXiv:2501.13956) | atomic facts, bitemporal graph | **semantic dimension**: dialogue is extracted into facts and edges with validity periods |
| RecMem (arXiv:2611.17921) | latent memory matrix + recent window | **activation dimension**: many events are folded recurrently into 16 learned vector slots |

All three share fixed-throughput capacity constraints, lossy encoding, and a future-relevance prior. That yields four diagnostic questions applicable to any new memory proposal: **Where is the code written? Where does the future-relevance prior come from (hand rule, self-editing, or learning)? How is the stored state read at decision time? What is the distortion metric (retrieval recall, QA accuracy, or downstream loss)?**

### Dreaming is a timing choice, not a representation

Background consolidation — sleep-time compute (arXiv:2504.13171) and the "dreaming" memory-organization line — sits on the timing axis (D), not the representation axis (A). Its essence is moving the organization of memory from the write-time instant to idle background compute, spending more compute to find a better compressed code or a more consistent summary. It is **orthogonal** to representation: an online memory system could add a background pass on top of the same state; conversely, sleep-time consolidation can act on plaintext memory.

Two cautions keep this honest. First, offline consolidation works on what was already recorded; like a replay simulator, its support is the trajectory actually traveled, so it can reorder and rewrite prior memories but cannot invent memories never seen (Dream-RSI, arXiv:2609.14858). Second, it should not be used as an automatic promotion mechanism for long-tail experience: the same line includes negative results for distilling accumulated trace guidance back into a prompt. The deeper isomorphism is that a learned recurrent memory and dreaming are both trying to approach a better rate-distortion code with extra compute — one at training time, baking the code into weights once and using it cheaply; the other at inference time, recomputing for flexibility at continuing cost.

## 4. Synthesis: Two Conclusions and Where Control Enters

### Two conclusions: what to store, how to use

> **The ceiling of a memory system is not the compression algorithm but the accuracy of its future-relevance prior.** Hand rules are a weak prior and lose long-tail preferences; model self-editing outsources the prior to an LLM's in-the-moment judgment; RL and end-to-end training learn it into a policy or into weights; dreaming recomputes it with background compute. Every "smarter memory" is upgrading this prior, not upgrading storage.

> **Storing is not using.** The objective is downstream decision loss, not the size of the store or even recall on its own. A memory system fails if the right part is not retrieved at the right time, if the read path is too expensive to use, or if the stored fact is retrieved but does not change the decision. Read path (E), timing (D), and the alignment between write-time compression and read-time access are therefore first-class design choices, not afterthoughts.

### Control comes last, but it is a hard constraint

Only after storage and use does control become the binding question. Once memory is persisted, recursed, and reused, it stops being an information problem and becomes a feedback system with gain greater than one: an error is not merely stored, it is inherited as a premise by later decisions. Deletability, auditability, and provenance are therefore not offset by lower latency or higher recall; they sit in a different objective function. This is why context-engineering approaches — Anthropic's minimal high-signal token set, Manus's file system as external memory — that are sufficient for capacity and recall still have to yield to an independently auditable, independently deletable, independently accountable subsystem in regulated settings.

The transfer rule follows the same order: start with what must be stored (capacity, fidelity, stability) and how it will be read; only then ask what control the setting demands, where the code lives, who writes it, and when it is consolidated. Conversely, **if a tension is irrelevant in your setting, do not pay for it**: putting a bitemporal graph database behind a recommendation task that serves only the model itself, or standing up a full MemGPT server for a 30-minute support chat, are the same mistake — paying a certain cost for governance against a risk that does not exist.

That is the harness framing of memory. A cross-run memory system is not a feature bolted onto a model; it is a subsystem with boundaries — what it stores, how it is read, who may write, and what must be deletable. Reliability comes from those boundaries, not from how much it manages to store.

## 5. Open Questions

1. **How can an explicit-implicit dual track be connected without contaminating itself?** RecMem lists explicit-plus-implicit coordination as future work. Structured summaries are auditable and latent vectors are efficient, but the two codes can disagree about the same fact; which one prevails, and who owns deletion when they conflict, is a multi-representation version of T7 with no clean answer yet.
2. **How large should a fixed capacity be, and who decides?** Is 16 a hyperparameter or should slots be allocated adaptively by user activity? Does a fixed budget treat long-tail users unfairly? This is an engineering question and also a product and compliance one.
3. **Can a future-relevance prior transfer across domains?** If the compressed code is valid only in one domain, it is a byproduct of one model rather than a reusable memory asset. That determines whether implicit memory can accumulate into organizational capital or must be retrained from scratch for every business.

## Appendix A: Worked Example — RecMem

This appendix instantiates one corner of the design space on a single system. It is an illustration to make the axes concrete and to expose the bills that corner leaves; it is not evidence for the general claims in §§1–4, which rest on the rate-distortion argument and the cross-family comparison.

RecMem is a useful worked case because it sits at one extreme and makes the price of that corner unusually explicit. The paper states three desiderata that must hold simultaneously; each maps directly to a tension named in §2.

| Requirement (source definition) | Meaning | Tension |
| :--- | :--- | :--- |
| **Space invariance** | Fixed per-user memory and a fixed recent window; decoding cost independent of history length | T1, T5 |
| **Semantic fidelity** | Retain long-term interests and core patterns under a fixed-capacity bottleneck, approaching a full-history model | T1, T2 |
| **Lifelong evolvability** | Stable rolling updates as new behavior arrives, without collapsing under accumulated recurrent error | T3, T4 |

The shape is simple. History is split into a **recent window** (the latest $N$ raw events, preserving immediate intent) and an **archive prefix** (all earlier history, right-aligned into $K$ non-overlapping segments of at most $L$ events each). Starting from a zero state, an update operator folds each prefix segment into a fixed memory matrix $M \in \mathbb{R}^{16 \times d}$ (16 slots by default). The decoder sees only the concatenation `[M; recent window]`, a constant 216 tokens.

### Mechanisms: each one answers a named difficulty

| Difficulty | Mechanism | Why it is designed this way |
| :--- | :--- | :--- |
| Compression and prediction are different tasks; fully shared parameters pull against each other, while separate backbones double parameters and lose shared sequence representation | **SplitTop-8/8/8 bifurcated encoder–decoder** (24 unique blocks, 16 active per path): 8 shared lower layers learn general behavioral dependencies; 8 encoder-top layers extract memory candidates (spectral normalization on the output projection); 8 decoder-top layers fuse memory with recent behavior | "Share low, split high": shared lower layers save parameters and reuse the sequence representation; split tops keep compression and prediction from interfering. Near-parameter controls (SharedStack-16, SplitTop-6/5/5, PHSTU at ~327M) stay at 41.57%/42.06% Recall@10, so the gain comes from the compression mechanism rather than parameter count. |
| Long-range extrapolation: trained on 1,200 steps, expected to run to 10,000 | **Per-segment local position indices** (each segment numbered from 0) | Avoids absolute-position out-of-range extrapolation; enables training at 1,200 and inference at 10,000 without retraining. |
| Writing candidate memory into the old state collapses the slots: standard attention-write, temperature-scaled attention-write, and NTM-style erase-write all collapse 16 slots to pairwise cosine similarity near 1.0 | **Slot-wise forget gate residual update**: compute an independent scalar gate per slot from the mean embedding of the current segment and broadcast a fused update (empty padded segments are skipped); large gates keep long-term stable preferences, small gates absorb recent change; project each slot onto an Euclidean ball of radius $\rho$ after each step | Only the gated residual preserves slot diversity (ablation cosine 0.891). The norm projection prevents magnitude blow-up after many recurrent steps and directly targets T4. |
| Long-chain gradient oscillation | **Burn-in + rollout curriculum**: keep $K$ fixed; run early segments without gradients and detach to reach a realistic non-zero state; enable backprop on later segments; lengthen the rollout from 1 to 5 during training | Lets the model adapt to the real state distribution before learning gradients; ablation adds +1.83 pt Recall@50. |
| Training-time segment compression disagrees with inference-time whole-block reading | **Stream-consistency training**: from the preceding state, the last two segments take two paths — sequential step-by-step update versus a single packed update — and KL divergence aligns the sequential branch (packed branch stop-gradient) | Aligns "what is compressed" with "what is read", reducing drift; paired with the stability analysis that cumulative state discrepancy stays bounded if the update contracts old error and has bounded per-step bias. |

The mechanisms are worth more than the specific numbers; the numbers are what make the corner credible. On MerRec (from Mercari, 5M+ users), training uses the first 1,200 events per user and evaluation covers 1,200–1,999, with extrapolation to 10,000:

- At a **constant 216 tokens**, RecMem retains **87.9%** of the HSTU-1200 baseline's Recall@10 (42.36% vs. 48.18%) and **97.0%** of its Recall@200 (72.20% vs. 74.44%).
- At the same budget it beats PHSTU by **+9.62 pt** Recall@10 and **+11.10 pt** Recall@200, as well as HSTU-Recent-200 and the equal-length retrieval baseline Ret-HSTU-16.
- The slots do store distant history. On samples whose target appears only in the archive prefix and not in the recent 200 events, the latest 20%, middle 60%, and oldest 20% archive layers add +4.576, +2.353, and +1.188 pt Recall@10 respectively (95% CI `[1.133, 1.241]`). Zeroing the 16 slots at inference time (history 2,000) drops Recall@10 from 41.35% to 20.23%.
- Extrapolation without retraining: on 6,422 fixed long-sequence users, all four metrics stay flat or rise slightly through 10,000 steps (for example, Recall@200 moves from 69.867% to 70.379%), with no capacity saturation or recurrent degradation.
- Cost (single GPU, `bfloat16`, batch size 64, history 2,000, controlled accounting excluding data loading, network, and remote storage): hot inference latency **7.653 ms** (8,363 users/s) vs. **106.613 ms** for HSTU-1200, an order of magnitude lower; peak memory **1.585 GB** (about one quarter); constant per-user persisted state that uses **54× less storage** than the linearly growing PHSTU at history 2,000, with the advantage growing with history.

### What the case proves, and the control bill it leaves

RecMem's value as a case is that it is not an exotic exception but the clean end of a spectrum. It shows that a fixed-capacity latent state trained end-to-end can preserve enough of a long history to stay near a full-history baseline while cutting read cost by an order of magnitude — and it does so by treating the future-relevance prior as the object being learned. The three desiderata are also a reusable acceptance checklist for any fixed-capacity long-term memory.

What it demonstrates is a clean answer to storing and reading; its bill is paid in control. The 16 slots are meaningful only for the "next item" downstream loss; changing the task or the domain requires retraining. The state produces no human-readable profile and no portable memory asset across systems. An error, an expired fact, or private data compressed into those vectors has no per-entry provenance and no "delete the $k$-th memory" interface; the only options are retraining or discarding the state. In a regulated, multi-tenant, or audited setting this corner is ruled out regardless of latency. It is telling that RecMem's own stated future work — an explicit-implicit dual track pairing latent memory with explicit structured summaries, plus multimodal semantic fusion — aims precisely at the T6/T7 debt.

### What is reusable and what is not

Five pieces of RecMem's mechanism list transfer to any fixed-capacity long-term memory: (1) the three requirements as an acceptance standard — space invariance, semantic fidelity, lifelong evolvability; (2) the "keep recent raw, compress archived" capacity split, with an $N$-event recent window, fixed slots, and a constant decoder budget; (3) slot-wise forget gating plus norm projection as a reusable answer to slot collapse; (4) burn-in + rollout curriculum and stream-consistency training against long-chain gradients and the train/inference reading mismatch; (5) per-segment local positions for extrapolating past the training horizon without retraining.

What does not transfer is the **task-internal, model-internal code**. The 16 vectors are meaningful only for the downstream loss they were trained for. The method can be copied; training a 16-slot state that does not collapse on a new domain requires that domain's data and training infrastructure. And the representation cannot settle T7: persistent reuse of a latent code without per-entry provenance or deletion is a structural liability wherever audit or privacy applies.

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
* Memory in the Age of AI Agents (Forms × Functions × Dynamics) — arXiv:2512.13564, https://arxiv.org/abs/2512.13564
* Write–manage–read memory survey — arXiv:2603.07670, https://arxiv.org/abs/2603.07670
* OWASP Agentic Top 10 (2026), ASI06 "Memory & Context Poisoning" — https://genai.owasp.org
* Anthropic — Effective context engineering for AI agents — https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents
* Manus — Context Engineering for AI Agents: Lessons from Building Manus — https://manus.im/blog/Context-Engineering-for-AI-Agents-Lessons-from-Building-Manus
