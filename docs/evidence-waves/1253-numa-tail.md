# Wave: entry 1253 (2026-12-24)

## 1253. numa balancing tail inflation: maximum cycle time 222.84ms enabled versus 99.98 disabled; rtf improves 36 percent — spiking network measurement — https://arxiv.org/html/2607.22275
- Grade: A- (controlled four-way allocator/balancing comparison, distribution-level analysis)
- Bucket: numa. NUMA balancing's damage is in the tail: cycle-time distributions develop long tails (max 222.84ms vs 99.98ms disabled) because synchronized parallel workloads advance at the speed of their slowest process. Real-time-factor improves 36% with balancing disabled. Synchronized multi-process inference inherits the same worst-of-N latency exposure to page migration.
