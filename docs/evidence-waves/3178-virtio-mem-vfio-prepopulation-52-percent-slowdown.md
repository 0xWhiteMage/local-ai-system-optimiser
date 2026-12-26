# Wave: entry 3178 (2026-12-26)

## 3178. vfio device attachment forces memory prepopulation and iotlb flushes costing 52 percent in memory reclaim performance: dma safety mechanisms interact with memory management — measurement — https://doi.org/10.1145/3689031.3717484

- Grade: A- (peer-reviewed measurement)
- Bucket: virtualization. The passthrough-memory interaction quantified: device passthrough pins memory management into worst-case behavior — memory operations must manipulate iommu mappings even for untouched memory. Explains part of the vm passthrough inference tax beyond pure compute: the memory subsystem itself runs slower with devices attached. Compounds the documented passthrough decode penalties.
