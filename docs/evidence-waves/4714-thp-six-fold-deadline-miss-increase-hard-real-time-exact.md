# Wave: entry 4714 (2026-12-26)

## 4714. transparent hugepages cause a six-fold increase in deadline miss rate under hard real-time scheduling because compaction stalls are unbounded making thp incompatible with latency-critical work — measurement — https://www.ijcaonline.org/archives/volume187/number131/chavali-ijca-2026-0d863fc2cc22.pdf

- Grade: B+ (controlled measurement)
- Bucket: linux-memory. The thp real-time failure: unbounded compaction stalls violate deadline guarantees structurally making thp always harmful for latency-critical inference serving — 6x deadline misses. unbounded stalls. incompatible.
