# Wave: entry 3943 (2026-12-26)

## 3943. memory overcommitment thresholds are difficult to predict but per-container swappiness tuning enables about 3x overcommit before thrashing: overcommit capacity is reclaim-policy-dependent — measurement — https://doi.org/10.1109/cloud.2017.33

- Grade: A- (peer-reviewed measurement)
- Bucket: linux-memory. The overcommit economics quantified: how much memory can be oversubscribed depends on which pages the kernel chooses to evict — swappiness tuning changes the safe overcommit ratio 3x. Memory capacity is partly policy-made. Overcommit limits are tunable but unpredictable.
