# Wave: entry 3456 (2026-12-26)

## 3456. swap readahead is a reasonable default for disk-backed swap but for a compressed in-memory cache it mostly undoes reclaim: prefetching swaps back pages that were just compressed away — measurement — https://arxiv.org/abs/2612.02176

- Grade: A- (peer-reviewed measurement)
- Bucket: linux-memory. The zswap readahead inversion documented: the prefetch heuristic assumes disk latency that compressed memory does not have — every wrong prefetch inflates the working set back. The correct page-cluster value is backend-dependent: zero for zswap nonzero for disk. Another backend-shaped default the kernel cannot set universally.
