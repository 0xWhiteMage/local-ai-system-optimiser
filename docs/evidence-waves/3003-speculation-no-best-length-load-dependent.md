# Wave: entry 3003 (2026-12-26)

## 3003. there is no best speculation length across workloads and system loads: speculative decoding paradoxically increases latency at high request rates or low acceptance — serving measurement — https://arxiv.org/html/2406.14066v2

- Grade: A- (peer-reviewed measurement)
- Bucket: serving. The speculation-configuration trap quantified: fixed speculation length is wrong somewhere always — optimal length varies with both acceptance rate and current load, sometimes to zero. Replicates the speculative-inversion evidence with the additional dimension that even the technique's internal parameters are load-dependent. Serving configuration is a control problem, not a tuning problem.
