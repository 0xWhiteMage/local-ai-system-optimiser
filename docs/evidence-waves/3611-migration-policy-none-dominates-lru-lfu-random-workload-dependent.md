# Wave: entry 3611 (2026-12-26)

## 3611. neither lru lfu nor random page migration policies dominate in tiered memory: effectiveness depends entirely on application behavior requiring dynamic per-workload policy selection — measurement — https://doi.org/10.1109/tc.2020.3036686

- Grade: A- (peer-reviewed measurement)
- Bucket: linux-memory. The migration-policy inversion documented: even random sometimes wins because locality assumptions fail — memory placement is so workload-dependent that no fixed policy beats adaptive selection. Dynamic selection gains 24 percent over static. The no-universal-answer pattern holds at the deepest memory-management layer.
