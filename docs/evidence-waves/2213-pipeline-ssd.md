# Wave: entry 2213 (2026-12-25)

## 2213. parallel pipelined loading achieves theoretical ssd bandwidth: 2.7-4x improvement over pytorch baseline — direct io plus pipeline design — measurement — https://link.springer.com/article/10.1007/s11227-025-07646-4
- Grade: A- (controlled measurement)
- Bucket: serving-config. The loading optimization ceiling reached: proper io engineering saturates the ssd — baseline loaders waste 3-4x of available bandwidth in serialization. Model loading speed is engine-quality-dependent, not hardware-determined, until the storage saturates. Another engine-owned but large effect: load-time differences across engines are implementation quality, not physics.
