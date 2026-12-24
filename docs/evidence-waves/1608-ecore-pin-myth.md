# Wave: entry 1608 (2026-12-24)

## 1608. e-core pinning is not a tail-latency fix on hybrid intel: paired measurement found distributions crossing with no reliable ranking — blanket affinity trades placement races for queueing delay — wakeup latency study — https://doi.org/10.20944/preprints202610.2635.v1
- Grade: B+ (controlled paired measurement)
- Bucket: scheduling. The folk remedy fails measurement: pinning interactive work to E-cores on hybrid Intel left median wakeup latency unchanged (43 vs 44us) while p99.9 diverged inconsistently — 5/30 floating and 4/30 pinned runs still exceeded 1ms. The slow wakeups all hit occupied target CPUs regardless of domain. Validates the project's refusal to automate hybrid affinity: no universal placement rule exists, and the intuition behind the popular fix is wrong.
