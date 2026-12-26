# Wave: entry 4852 (2026-12-26)

## 4852. setting dirty bytes to 64-128mb instead of ratio defaults reduces maximum database latency to one quarter of worst case because writeback batches stay below raid cache capacity — measurement — https://arxiv.org/abs/1906.09667

- Grade: B+ (controlled measurement)
- Bucket: linux-memory. The dirty-bytes fix validated: byte-based limits sized to storage cache capacity eliminate the giant-stall mode at modest throughput cost — 4x latency improvement. capacity-matched. tunable win.
