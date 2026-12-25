# Wave: entry 2163 (2026-12-25)

## 2163. mmap model loading cost steps up 2.22x when page cache falls below model size: 99.6 percent of excess io is page reloading because gpu-transferred pages stay active and evict unread pages — kernel-mechanism measurement — https://www.manuscriptlink.com/society/kips/conference/ack2026/file/downloadSoConfManuscript/abs/KIPS_C2026B0093F
- Grade: A- (kernel-mechanism measurement)
- Bucket: memory-management. The mmap loading pathology mechanized precisely: the kernel's lru treats freshly-read pages as valuable exactly when they're worthless — already copied to gpu, never needed again. They evict the unread model pages instead, causing reload. Direct io constant regardless of memory pressure; but partial offload inverts the ranking entirely — read() fails without cache while mmap works. No single optimum across conditions, validated with measurements.
