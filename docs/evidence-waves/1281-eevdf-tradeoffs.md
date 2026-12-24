# Wave: entry 1281 (2026-12-24)

## 1281. eevdf scheduler trade-offs measured: 99th percentile latency improved 37-41 percent under load but median latency 23 percent worse — scheduler evaluation — https://urn.kb.se/resolve?urn=urn%3Anbn%3Ase%3Aliu%3Adiva-205957
- Grade: B+ (controlled kernel-version comparison, percentile-decomposed)
- Bucket: kernel-versions. Linux 6.6's EEVDF scheduler versus CFS measured: tail latency (P90/P99) improves 37-41% under heavy traffic but median latency worsens 23% and throughput slightly regresses. Scheduler generations trade median for tail — kernel version choice is a latency-profile choice, and 'newer is better' is workload-shape dependent.
