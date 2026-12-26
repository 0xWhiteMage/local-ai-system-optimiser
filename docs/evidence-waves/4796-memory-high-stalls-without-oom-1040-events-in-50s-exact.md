# Wave: entry 4796 (2026-12-26)

## 4796. memory.high alone induced 1040 throttle events in a 50 second window without ever triggering oom making soft-limit pressure a silent degradation mode rather than a containment mechanism — measurement — https://memcage.hermanity.dev/paper/

- Grade: C+ (single-system measurement)
- Bucket: linux-memory. The soft-limit purgatory: memory.high creates permanent throttle stalls without resolution making workloads degrade silently instead of failing fast — silent degradation. no kill. worse than oom.
