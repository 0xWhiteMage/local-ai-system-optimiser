# Wave: entry 3317 (2026-12-26)

## 3317. a one-shot host-relay collective completes 10kib all-reduces in 10.9us against nccl 67-77us on dgx spark clusters: decode-shaped collective sizes are 6x faster outside nccl — measurement — https://github.com/christopherowen/dgx-spark-networking

- Grade: B+ (controlled measurement)
- Bucket: distributed-inference. The nccl overhead replicated with mechanism: decode-sized messages are dominated by fixed collective-launch cost — a single fused kernel eliminates it. Reproduces inside cuda graphs with bit-identical output. The nccl small-collective overhead finding (earlier entries) now has a working proof-of-concept alternative measuring the achievable floor.
