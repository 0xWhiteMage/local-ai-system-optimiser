# Wave: entry 3438 (2026-12-26)

## 3438. increasing active experts costs 15-20 percent throughput at large batches but only 5-8 percent at small batches: batching gains and expert breadth trade against each other in moe serving — measurement — https://dl.acm.org/doi/full/10.1145/3731599.3767706

- Grade: A- (peer-reviewed measurement)
- Bucket: moe. The moe batching interaction quantified: batch size and expert count are not independent levers — the utilization strategy amplifies the routing cost. Operators cannot optimize batching and model architecture separately. Confirms moe serving configuration is a joint problem not separable knobs.
