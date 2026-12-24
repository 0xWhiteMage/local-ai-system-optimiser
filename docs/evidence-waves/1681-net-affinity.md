# Wave: entry 1681 (2026-12-24)

## 1681. network affinity conventional wisdom inverted: application and flow on the same core is the worst placement (20 gbps) while same socket different cores is best (39 gbps) — end-system affinity measurement — https://www.es.net/assets/pubs_presos/FGCS-Hanford.pdf
- Grade: A- (systematic measurement)
- Bucket: networking. Cache-intuition fails for networking: co-locating flow processing with the consuming application on the same core halves throughput versus spreading across same-socket cores, because the receiver processing itself contends. Affinity decisions are relational to the workload pipeline, not universal — more evidence against automated affinity prescription, and relevant to inference serving's network-facing cores.
