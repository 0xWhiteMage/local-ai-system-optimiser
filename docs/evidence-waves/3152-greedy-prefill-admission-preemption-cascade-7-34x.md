# Wave: entry 3152 (2026-12-26)

## 3152. greedy prefill admission ignoring future kv needs causes overflow-preemption-recompute cascades: predictive kv-aware scheduling achieves up to 7.34x throughput on long context — measurement — https://dl.acm.org/doi/pdf/10.1145/3806645.3807819

- Grade: A- (peer-reviewed measurement)
- Bucket: serving. The admission-control mechanism nailed: schedulers that admit work without modeling its decode-phase memory requirements create their own preemption storms — the thrashing is scheduler-induced, not load-induced. The capacity-cliff finding refined: the cliff is partly an artifact of greedy admission. Serving capacity is partly a scheduling-intelligence property.
