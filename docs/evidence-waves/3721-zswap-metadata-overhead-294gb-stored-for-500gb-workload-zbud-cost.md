# Wave: entry 3721 (2026-12-26)

## 3721. standard zswap with zbud requires 294gb of memory to compress a 500gb workload because 2-to-1 compression limits and 24 bytes metadata per page: compression overhead consumes much of the theoretical saving — measurement — https://doi.org/10.1145/3373376.3378451

- Grade: A- (peer-reviewed measurement)
- Bucket: linux-memory. The compression net-savings reality documented: metadata and pool allocation overheads mean nominal compression ratios overstate actual savings — the compressed pages still live in dram. Packing layout multiplies reclaimable memory 2x at identical compressors. Compression effectiveness is a net-of-overhead calculation not a ratio.
