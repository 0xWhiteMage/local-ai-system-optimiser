# Wave: entry 1728 (2026-12-24)

## 1728. io scheduler choice is an energy variable: kyber draws 87.37w cpu versus none's 71.76w at high queue depth — 17.86 percent lower efficiency — iiswc measurement — https://atlarge-research.com/pdfs/2026-iiswc-nvme-energy.pdf
- Grade: A- (peer-reviewed measurement)
- Bucket: io-storage. Scheduler CPU overhead becomes a power line item at high IO rates — the scheduler decision affects energy independent of its latency/throughput trade-offs. Storage-stack energy is CPU-dominated, so io scheduler choice belongs in power analysis alongside frequency and C-state policy.
