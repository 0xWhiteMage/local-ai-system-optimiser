# Wave: entry 2564 (2026-12-25)

## 2564. pytorch expandable segments halves fragmentation gap: peak reserved memory minus 10.8 percent, fragmentation headroom minus 52 percent, throughput unchanged — production ab test at meta — https://github.com/meta-pytorch/torchrec/commit/6d0e0b6bdf1e547d76d7c8647f3432d5455d23ab
- Grade: A- (production A/B measurement)
- Bucket: inference-architecture. The pytorch allocator fragmentation remedy quantified in production: expandable segments cuts 7gb of waste on an 8x a100 deployment at zero throughput cost. Environment variable configuration, engine owned — but the magnitude documents how much gpu memory the default allocator wastes. Serving deployments on constrained hardware should evaluate it — user advisory evidence.
