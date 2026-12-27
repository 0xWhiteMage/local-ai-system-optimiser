# Wave: entry 9580 (2026-12-26)

## 9580. Systems analysis of agentic cache semantics: KV cache management assumes prompts arrive once and grow append-only, but agentic conversations evolve through policy-driven editing — failed tool calls retried, stale outputs dropped, trajectories pivoted — so identical content moves to new positions invalidating exact-prefix caches, and no existing primitive lets a policy direct the serving system to remove or replace a span of cached content; production agentic harnesses fall back to re-prefill on every edit, paying full prefix-recomputation cost. Agentic workload cache costs are structurally higher than chatbot costs because the editing pattern breaks the foundational reuse assumption. https://arxiv.org/abs/2606.01065

- Grade: B+
- Bucket: memory-hierarchy
