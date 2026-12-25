# Wave: entry 2316 (2026-12-25)

## 2316. decode per-step cost is stable and linear in output length at typical context: attention cost grows slowly with kv — cached inference converts compute to memory reads — measurement — http://arxiv.org/pdf/2506.07311
- Grade: B+ (measurement)
- Bucket: inference-architecture. The caching benefit quantified at small scale: kv caching converts exponential attention recomputation into linear memory reads — the foundational tradeoff of inference. Latency scaling 2x across 128-2048 tokens versus 10x-per-doubling uncached. Memory-capacity-for-compute is the core inference trade, and kv capacity decisions are performance decisions.
