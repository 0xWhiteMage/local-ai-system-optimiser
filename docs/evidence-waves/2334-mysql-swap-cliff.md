# Wave: entry 2334 (2026-12-25)

## 2334. mysql swap degradation quantified: qps halves with moderate swap activity, collapses 7x when heavily oversubscribed — latency grows 3-10x — measured — https://www.percona.com/blog/impact-of-swapping-on-mysql-performance/
- Grade: B+ (controlled measurement)
- Bucket: memory-management. The swap-cost magnitude reference: even ssd swap exacts massive performance penalties when active — the swapout path is never free. Quantifies why memory sizing matters: oversubscription penalties are superlinear. Inference hosts under memory pressure face the same cliff — prevention through capacity planning beats reclamation tuning.
