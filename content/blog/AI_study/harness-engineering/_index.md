---
title: "Harness Engineering 合集"
date: 2026-07-17T22:34:14+08:00
lastmod: 2026-12-12T15:42:45+08:00
draft: false

categories:
  - "AI Study"
tags:
  - "AI Study"
  - "LLM"
  - "Harness Engineering"
slug: "harness-engineering"
---
This series is built around one core thesis:

```text
The LLM is a probabilistic engine.
The harness is the deterministic runtime wrapped around it.
System reliability comes from better boundaries, not bigger models.
```

The seven articles progress from *why* to *what* to *how* to *closed-loop*, then extend the argument from boundary design to horizon length: first arguing why the harness is the real key to reliability, then breaking down its two pillars (context management and deterministic guardrails), landing on closed-loop control and comparator design, and finally treating the dependency-chain length of long-running agents as a problem that context engineering alone cannot solve.

## Articles

* [01 · From Prompts to Autopilot](https://cj9208.github.io/blog/ai_study/harness-engineering/from-prompts-to-autopilot-why-harness-engineering-is-the-true-key-to-llm-reliability/)
  Why prompt engineering is not the answer: defines harness engineering through closed-loop control theory, and explains the paradigm shift from prompts to autopilot.
* [02 · The Algorithm of Compute](https://cj9208.github.io/blog/ai_study/harness-engineering/the-algorithm-of-compute-why-modern-agent-harnesses-focus-80-of-their-design-on-context-management/)
  The modern architecture formula: orchestration and guards offloaded, verification stateless and contract-first, context treated as RAM — and why 80% of design effort goes to context.
* [03 · Beyond the Echo Chamber](https://cj9208.github.io/blog/ai_study/harness-engineering/beyond-the-echo-chamber-engineering-resilient-llm-agent-harnesses/)
  Production hardening: loop bifurcation, deterministic guardrails, and validation layers targeting confirmation bias, infinite reasoning loops, and accidental environment corruption.
* [04 · The Systems Engineering of LLM Context Management](https://cj9208.github.io/blog/ai_study/harness-engineering/the-systems-engineering-of-llm-context-management/)
  A four-layer memory operating system: KV-cache-stable prefixes, progress artifacts, sub-agent isolation firewalls, and lazy-loaded tool registries with pruning.
* [05 · Harness as an OS](https://cj9208.github.io/blog/ai_study/harness-engineering/harness-as-os-reasonix/)
  Designing the harness like an operating system: deterministic prefix caching as memory layout optimization, unified graceful fallback as distributed exception management.
* [06 · The Comparator Trap](https://cj9208.github.io/blog/ai_study/harness-engineering/the-comparator-trap-why-high-stakes-ai-fails/)
  Why high-stakes domains fail: open-loop toaster designs versus closed-loop control; coding agents succeed because of an observability dividend, not easier tasks.
* [07 · The r^H Law](https://cj9208.github.io/blog/ai_study/harness-engineering/long-horizon-reliability-dependency-chains/)
  An extension from boundary design to time: once a run lasts hours or days, reliability is governed by the length of the dependency chain, and success decays as r^H. Covers lowering the effective horizon, keeping state across a long chain (durable state, reset vs compaction), and a runtime loop that locates, contains, and verifies failures. A delta on articles 02 and 04, which own the single-loop context layer.
* [(TO DO) 08 · Memory]

## Related Notes On This Site

This series is the worldview behind several architecture notes here:

- The RAG orchestration architecture set ([overview](https://cj9208.github.io/blog/ai_study/rag-orchestration-architecture/)) applies these boundary and closed-loop principles to a retrieval-augmented system.
- [A First-Principles Architecture for Agent Routing and Safety Harnesses](https://cj9208.github.io/blog/ai_study/agent-routing-safety-harness/) restates this series' principles as a formal first-principles derivation.

Suggested order: start with 01 for the core concept, go deep on context with 02 and 04, add production hardening with 03, broaden to the OS view with 05, close with 06 on the comparator trap in high-stakes domains, and extend to long-horizon reliability with 07.
