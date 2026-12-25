# Wave: entry 2645 (2026-12-25)

## 2645. kv cache memory per token demand: 800kb per token for 13b mha model, single request up to 1.6gb — memory bound serving arithmetic — pagedattention analysis — https://arxiv.org/abs/2309.06180
- Grade: A (peer-reviewed analysis)
- Bucket: inference-architecture. The kv memory arithmetic canonical: per token cost times context times concurrency equals the memory budget — the constraint is exact and calculable. Serving capacity is a memory equation before anything else. Compute speed grows faster than memory capacity across generations — memory becomes relatively scarcer. Foundational sizing evidence.
