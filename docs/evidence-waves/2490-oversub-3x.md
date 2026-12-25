# Wave: entry 2490 (2026-12-25)

## 2490. unified memory oversubscription increases batch time over 3x: eviction dominates and erases interconnect advantages — platform differences flatten under oversubscription — taco measurement — https://dl.acm.org/doi/10.1145/3632953
- Grade: A (peer-reviewed measurement)
- Bucket: memory-management. The oversubscription cliff mechanized in cuda unified memory: eviction cost dominates everything once capacity is exceeded — nvlink versus pcie stops mattering because eviction determines total time. Memory capacity is the hard wall; exceeding it doesn't degrade gracefully, it regime-changes. Connects to the capacity-cliff evidence at the driver level.
