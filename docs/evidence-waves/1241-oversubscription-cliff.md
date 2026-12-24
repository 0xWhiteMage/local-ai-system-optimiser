# Wave: entry 1241 (2026-12-24)

## 1241. unified memory oversubscription cliff measured across gh200 gb200 gb10: near-resident bandwidth to 90 percent capacity then collapse — placement-controlled microbenchmarks — https://arxiv.org/pdf/2610.20354
- Grade: A (controlled placement microbenchmarks across three platforms)
- Bucket: oversubscription. The managed-memory capacity cliff quantified: GB200 sustains 4683-4736 GB/s to 90% of capacity, then drops to 2385 at 105% and 968 at 125%; GH200 falls to 424 GB/s at 125%. Below the boundary performance is near-native; above it, execution stops being bandwidth-limited and becomes migration/eviction-limited. Oversubscription is a cliff edge — capacity planning must respect the boundary exactly.
