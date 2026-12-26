# Wave: entry 3512 (2026-12-26)

## 3512. iommu translation creates an iotlb wall capping network throughput at 150 of 185 gbps with stock management scaling only 3.8x at 16 cores versus 14.4x without: dma translation is a concurrency bottleneck — measurement — https://peerj.com/articles/cs-1385/

- Grade: A- (peer-reviewed measurement)
- Bucket: linux-io. The iommu cost structure quantified at high bandwidth: translation misses throttle dma independent of cpu headroom — throughput plateaus with cpu utilization stuck at 60 percent. The bottleneck is iotlb miss service rate not compute. High-speed device data paths inherit a translation layer whose cost grows with concurrency.
