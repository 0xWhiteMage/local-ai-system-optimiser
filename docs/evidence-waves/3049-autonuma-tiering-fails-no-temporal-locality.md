# Wave: entry 3049 (2026-12-26)

## 3049. autonuma tiering benefits are modest on graph analytics because most pages are accessed once with no temporal locality: object-level placement beats it 21-51 percent — measurement — https://arxiv.org/html/2212.04344

- Grade: A- (peer-reviewed measurement)
- Bucket: linux-memory. The locality assumption documented failing: page-tier migration pays off only when pages are re-referenced — streaming workloads pay migration costs for zero benefit. Direct mechanism evidence for why automatic memory management cannot serve inference decode: model weights are re-read every token (good locality) but kv streaming and single-pass data are not. Tiering policy must match reference behavior, which varies within one process.
