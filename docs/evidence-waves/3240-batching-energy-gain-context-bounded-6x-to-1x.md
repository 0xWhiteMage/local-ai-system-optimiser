# Wave: entry 3240 (2026-12-26)

## 3240. the batching energy gain collapses with context length: batch-16 versus batch-1 token energy gain falls from 6.31x at context 512 to 1.17x at context 4k — measurement — https://www.computer.org/csdl/proceedings-article/iiswc/2026/428300a188/2l8LAnaPG2Q

- Grade: A- (peer-reviewed measurement)
- Bucket: energy. The batching-efficiency boundary quantified: long contexts erase the energy amortization that batching provides — kv cache energy dominates the marginal token cost. Long-context serving cannot batch its way to efficiency. Explains why energy claims from short-context benchmarks fail transfer to agentic workloads: the amortization assumptions break.
