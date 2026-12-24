# Wave: entry 1171 (2026-12-24)

## 1171. mglru reclaim improvements in linux 7.2: mongodb +30.1 percent throughput and -35.6 percent page-ins, over 100 percent on hdd — lwn patch analysis — https://lwn.net/Articles/1063468/
- Grade: A- (upstream merged patches with controlled YCSB measurements)
- Bucket: kernel-versions. Linux 7.2's reclaim-loop and dirty-folio handling: MongoDB YCSB throughput +30.1% and latency -23.5% with page-ins down 35.6% on NVMe, exceeding 100% gains on HDD — file-cache-heavy workload performance is materially kernel-version dependent, and mmap-model-serving machines sit exactly in this workload class.
