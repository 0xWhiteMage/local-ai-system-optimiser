# Wave: entry 5013 (2026-12-26)

## 5013. scaling from tp4 to tp8 collapses end-to-end latency from 210 to 1520ms with tpot rising to 11.56ms while ttft still improves making parallelism inversion exact — measurement — https://arxiv.org/html/2507.14392

- Grade: A- (controlled measurement)
- Bucket: serving-evidence. The tp inversion replicated exactly: prefill keeps improving with parallelism while decode collapses making optimal tp degree workload-phase-dependent — inversion quantified. replicated.
