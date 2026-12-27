# Wave: entry 9406 (2026-12-26)

## 9406. Agentic-fleet concurrency inversion measured: raising concurrency from 20 to 32 robots reduces throughput from 2.4 to 0.6 requests/s as repetitive prefill displaces generation — more concurrency means less throughput once KV thrashing begins; a static active-episode admission cap restores 2.24 req/s and raises completed episodes 1.30 to 5.00-5.55/min. Admission control is the fix, not more capacity. https://arxiv.org/abs/2611.01404

- Grade: A
- Bucket: memory-hierarchy
