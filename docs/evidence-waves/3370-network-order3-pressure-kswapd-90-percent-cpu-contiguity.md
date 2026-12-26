# Wave: entry 3370 (2026-12-26)

## 3370. udp-storm order-3 allocation pressure drives kswapd to 90 percent cpu scanning while order-0 memory remains abundant: the bottleneck is contiguity not memory — measurement — https://www.spinics.net/lists/kernel/msg6158546.html

- Grade: B+ (kernel-developer reproduction)
- Bucket: linux-memory. The high-order allocation trap quantified: network buffers need contiguous memory that fragmentation destroys — free memory plentiful yet unusable. Kswapd burns cpu hunting what cannot be found. Explains network degradation under memory pressure on busy hosts: the failure is geometric not volumetric.
