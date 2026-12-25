# Wave: entry 2127 (2026-12-25)

## 2127. numa balancing scan mechanics quantified: 2.5gb/s maximum scan rate means one pass over an 84gb process takes 33 seconds — tail cycle times 222ms enabled versus 99ms disabled — mechanism-instrumented measurement — https://arxiv.org/html/2607.22275
- Grade: A- (mechanism-instrumented measurement)
- Bucket: numa. The autonuma cost structure exposed: hinting faults inject latency directly into application threads, and the scan rate means each page yields one observation per minute-timescale pass — the feedback loop is far too slow for dynamic workloads. Disabling eliminated the latency tail entirely (standard deviation halved). Production evidence that numa balancing's cost is structural to its design, not a tuning failure.
