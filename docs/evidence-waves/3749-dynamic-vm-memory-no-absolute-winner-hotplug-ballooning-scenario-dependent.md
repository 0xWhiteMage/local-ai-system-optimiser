# Wave: entry 3749 (2026-12-26)

## 3749. dynamic vm memory management has no universally best technique: hotplug versus ballooning each win in different scenarios — measurement — https://doi.org/10.1109/tpds.2014.2320915

- Grade: A- (peer-reviewed measurement)
- Bucket: linux-memory. The memory-management no-winner result documented: even mature vm technologies resist universal ranking because effectiveness depends on workload memory behavior — ballooning wins for cache-heavy work where dropping clean pages is cheap, hotplug wins where precision matters. Memory technique selection is scenario-dependent. Validates no-universal pattern at vm layer.
