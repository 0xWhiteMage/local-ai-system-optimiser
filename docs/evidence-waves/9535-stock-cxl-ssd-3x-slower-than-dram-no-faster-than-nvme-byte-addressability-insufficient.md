# Wave: entry 9535 (2026-12-26)

## 9535. CXL storage measurement for LLM prefix caching: block I/O interface costs — CPU cache contention and host-DRAM staging — persist even with DRAM as the storage medium, and a stock CXL-SSD remains about 3× slower than local DRAM while no faster than a plain NVMe SSD, with generic prefetching providing little benefit; byte-addressable access alone does not deliver the CXL promise because the semantic gap between the serving engine knowing which KV chunks will be consumed and the device controlling placement is unbridged. Memory-tier hardware benefits are interface-semantics dependent, not bus dependent. https://arxiv.org/abs/2609.26828

- Grade: A-
- Bucket: memory-hierarchy
