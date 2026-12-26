# Wave: entry 4667 (2026-12-26)

## 4667. out-of-band gpu power cap changes take up to 40 seconds to execute while in-band changes apply within milliseconds making reactive power control impossible through management interfaces — measurement — https://arxiv.org/pdf/2308.12908

- Grade: A- (production measurement, cloud provider)
- Bucket: gpu. The power control latency classes: oob management interfaces are 1000x slower than in-band driver control making cluster-level power management structurally unable to react to workload shifts — 40 seconds oob. ms in-band. latency stratified.
