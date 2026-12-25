# Wave: entry 2256 (2026-12-25)

## 2256. tp2 beats pp2 in 93 of 96 matched comparisons on two-node spark clusters: scaling 1.36-1.68x median 1.59 — systematic measurement — https://arxiv.org/html/2611.20289
- Grade: A- (systematic target-hardware measurement)
- Bucket: gb10-cluster. The parallelism-strategy question answered for dual-spark clusters: tensor parallelism dominates pipeline parallelism across nearly all models and concurrencies. The low-concurrency gap is largest — exactly where local serving lives. Cluster configuration guidance is now evidence-backed: tp first, pp only when forced by memory capacity.
