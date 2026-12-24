# Wave: entry 1751 (2026-12-24)

## 1751. nvidia dynamo vendor documentation: numa binding worth roughly 10 percent throughput at high concurrency, with gb200-specific traps — hbm appears as a cpuless numa node you must not bind to — official docs — https://docs.nvidia.com/dynamo/dev/cli/operations/numa-binding
- Grade: A- (vendor documentation with numbers)
- Bucket: numa. Rare vendor-quantified numa guidance: 10% at high concurrency when locality is the bottleneck — and the conditional matters, 'when NUMA locality is a bottleneck'. Vendor documentation now includes the caveat structure itself. The HBM-as-NUMA-node trap is notable: platform evolution keeps creating new wrong-default configurations that look correct in topology tools.
