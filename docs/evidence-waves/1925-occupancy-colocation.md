# Wave: entry 1925 (2026-12-25)

## 1925. achieved occupancy misleads colocation decisions: kernels at 6.25 percent occupancy can saturate gpu resources — limiting sms to occupancy increases kernel time 15.8x — measurement pitfalls study — https://arxiv.org/html/2501.16909v2
- Grade: A- (controlled counter-example measurement)
- Bucket: interference. The occupancy-based sharing fallacy quantified: low occupancy does not mean low resource consumption — memory bandwidth and other shared resources saturate independently. Colocation decisions based on occupancy can be catastrophically wrong (15.8x slowdown). More mechanism evidence for why gpu sharing tail effects are large and why sm partitioning doesn't isolate memory — the shared resource is never the one being measured.
