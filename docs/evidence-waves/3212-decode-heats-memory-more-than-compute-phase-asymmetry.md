# Wave: entry 3212 (2026-12-26)

## 3212. the decode phase heats gpu memory more than compute because of frequent memory-controller access versus bulk transfers: thermal profiles are phase-asymmetric requiring phase-aware scheduling — measurement — https://arxiv.org/html/2501.02600

- Grade: A- (peer-reviewed measurement)
- Bucket: thermals. The thermal phase asymmetry documented: memory-bound decode shifts heat generation into the memory subsystem — thermal management monitoring only compute temperature misses where decode heat goes. Thermal-aware scheduling improves throughput up to 41 percent at high ambient by accounting for this. Inference thermal behavior cannot be read from gpu core temperature alone.
