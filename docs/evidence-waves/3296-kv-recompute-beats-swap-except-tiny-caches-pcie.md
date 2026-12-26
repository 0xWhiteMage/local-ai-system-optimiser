# Wave: entry 3296 (2026-12-26)

## 3296. kv recomputation beats swapping at all but the smallest cache sizes: swap-in over pcie is the binding constraint — the crossover sits below 100 kv blocks versus 100k total — measurement — https://arxiv.org/html/2411.07447v4

- Grade: A- (peer-reviewed measurement)
- Bucket: kv-cache. The preemption-recovery verdict quantified: recomputation is nearly always cheaper than retrieval because pcie bandwidth cannot feed the transfer — the weight-loading fixed cost dominates only for tiny caches. Preemption design must assume recompute economics: swap-out is dead weight except on end devices or multi-tenant memory sharing.
