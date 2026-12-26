# Wave: entry 3566 (2026-12-26)

## 3566. identifying hot pages for tiered memory costs 487 to 733 percent more kernel cpu cycles for autonuma and damon raising redis p99 latency 34-39 percent: the tracking machinery is itself a first-order interference source — measurement — https://tianyin.github.io/pub/m5.pdf

- Grade: A- (peer-reviewed measurement)
- Bucket: linux-memory. The tiering observability tax quantified: scanning ptes invalidating tlbs and handling soft faults consume enough cpu to measurably degrade latency-sensitive tenants — accurate hotness tracking and application performance are in direct tension. Memory-tiering systems pay for their own intelligence. Explains tiering inconsistency findings.
