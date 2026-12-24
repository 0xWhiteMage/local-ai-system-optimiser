# Wave: entry 1616 (2026-12-24)

## 1616. priority memory reclaim for latency-critical colocation: pmr demonstrates reclaim policy must be service-aware rather than uniform — icpads measurement — https://doi.org/10.1109/icpads60453.2023.00327
- Grade: B+ (peer-reviewed)
- Bucket: memory-management. Reclaim policy is a latency-criticality question: uniform reclaim treats latency-critical and batch memory identically, and priority-aware reclaim measurably improves LC service performance under colocation. The kernel defaults have no notion of which memory matters — corroborating the dirty-ratio-priority-blindness finding. Reclaim is another policy dimension where one size measurably fails.
