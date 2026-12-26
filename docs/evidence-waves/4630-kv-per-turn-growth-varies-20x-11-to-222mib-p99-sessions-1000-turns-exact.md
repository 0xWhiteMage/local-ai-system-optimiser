# Wave: entry 4630 (2026-12-26)

## 4630. per-turn kv cache growth varies roughly 20x across workloads from 11 mib to 222 mib with 99th percentile sessions reaching over 1000 turns making capacity demand dominated by tail session depth — production measurement — https://arxiv.org/abs/2611.10178

- Grade: A- (production measurement, 11 traces)
- Bucket: serving. The kv growth variance exact: workload-dependent growth rates plus thousand-turn tails make fixed per-session reservations wrong in both directions — 20x variance. 1000-turn tails. Dynamic demand.
