# Wave: entry 3398 (2026-12-26)

## 3398. different ksm configurations are required for maximum savings across workload memory patterns and frequent copy-on-write breaks nullify deduplication benefits entirely — measurement — https://doi.org/10.1109/hipc.2013.6799096

- Grade: A- (peer-reviewed measurement)
- Bucket: linux-memory. The ksm no-universal-answer documented: scan aggressiveness must adapt to workload sharing characteristics — static configuration either wastes cpu scanning or misses savings. Worst case deduplication actively thrashes. Memory deduplication is a vm-consolidation technique not an inference technique: nothing to tune universally.
