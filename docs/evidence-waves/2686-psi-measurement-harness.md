# Wave: entry 2686 (2026-12-26)

## 2686. measured low-ram host tuning harness: psi full stall seconds, vmstat zswap deltas, and agent latency percentiles as the ground truth — one variable at a time methodology — operator measurement — https://github.com/Azathothas/ToolKit/issues/47

- Grade: C+ (operator measurement harness)
- Bucket: measurement-methodology. Independent convergence on PSI as the ground truth for memory-pressure tuning: the harness measures psi full stall deltas, per-vmstat counters, and p50/p95/p99 latency per configuration — and caught its own methodology flaw (constant-fill data compresses to almost nothing, flattering every compressed-swap setup; realistic data needed). The synthetic-data flatters-compression pitfall is a general measurement hazard for any compressed-memory evaluation. Validates the doctor's new PSI detection as the operationally correct signal.
