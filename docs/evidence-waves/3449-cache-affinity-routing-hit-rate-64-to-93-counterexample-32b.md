# Wave: entry 3449 (2026-12-26)

## 3449. prefix-affinity routing raises kv hit rate from 64 to 93 percent but two 32b workloads are counterexamples where residual load skew erases the improvement: gate affinity with shadow replay — measurement — https://arxiv.org/html/2608.19677

- Grade: A- (peer-reviewed measurement)
- Bucket: serving. The affinity-routing conditional documented: the technique wins 2.3-4.2x capacity where reuse is rich but loses where load skew dominates — workload shape decides the sign again. Even the biggest serving wins are conditional. Recommendations must carry their gating conditions or they are noise.
