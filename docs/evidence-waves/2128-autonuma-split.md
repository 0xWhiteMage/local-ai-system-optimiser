# Wave: entry 2128 (2026-12-25)

## 2128. autonuma helps some workloads 26 percent and hurts others 72 percent on the same platform: global-state awareness required to pick correctly — cross-workload measurement — https://dl.acm.org/doi/fullHtml/10.1145/3671016.3671380
- Grade: A (peer-reviewed cross-workload measurement)
- Bucket: numa. The enable-or-disable decision measured as workload-dependent at the extreme: redis degraded 0.72x with balancing enabled while canneal improved 0.26x — on the same hardware. No static answer exists even per-machine; the kernel default is wrong for someone always. The correct response is measurement-guided per-workload selection, which no os currently automates correctly.
