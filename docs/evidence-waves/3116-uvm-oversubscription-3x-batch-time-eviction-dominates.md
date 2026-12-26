# Wave: entry 3116 (2026-12-26)

## 3116. cuda unified memory oversubscription increases driver batch time more than 3x with eviction dominating total time across all interconnects: the uvm advantage vanishes exactly when memory is tight — kernel-driver measurement — https://dl.acm.org/doi/10.1145/3632953

- Grade: A (peer-reviewed measurement)
- Bucket: memory-internals. The uvm capacity cliff mechanized: eviction costs page-table updates on both devices plus data transfer, erasing every advantage the unified memory abstraction provides — oversubscribed uvm is worse than explicit management. Direct evidence for capacity planning being the only protection: convenience memory abstractions have cliff edges, not graceful degradation. Memory headroom is insurance against nonlinear penalty.
