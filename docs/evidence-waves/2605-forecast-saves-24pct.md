# Wave: entry 2605 (2026-12-25)

## 2605. forecast aware autoscaling saves 20-24 percent instance hours versus reactive: immediate scale up does not benefit but immediate scale down harms slos — acm measurement — https://dl.acm.org/doi/10.1145/3771576
- Grade: A- (peer-reviewed measurement)
- Bucket: inference-architecture. The autoscaling asymmetry measured: scaling decisions are asymmetric in consequence — late upscale costs little at low traffic, early downscale violates slos. Capacity management policy shapes both cost and latency. Datacenter scale concern but mechanism applies to multi node hobbyist clusters.
