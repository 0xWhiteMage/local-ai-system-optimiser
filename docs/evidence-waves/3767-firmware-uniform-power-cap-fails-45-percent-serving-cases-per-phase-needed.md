# Wave: entry 3767 (2026-12-26)

## 3767. uniform gpu power capping fails in 45 percent of serving deployments missing tpot targets because decode and prefill need different caps: fixed caps cannot serve phase-dependent power needs — measurement — https://arxiv.org/abs/2612.35957

- Grade: A- (systematic measurement, 396 cases)
- Bucket: amdmem. Direct evidence on gpu power management: uniform caps slow decode gpus past latency targets in 79 percent of failures while per-phase caps raise tokens-per-joule a median 44 percent — power management works only when phase-aware which a system utility cannot be. Confirms power-cap targets must stay experimental and explicit: uniform capping is measurably harmful nearly half the time.
