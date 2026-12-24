# Wave: entry 1169 (2026-12-24)

## 1169. cxl expander with dma reaches 51 gb/s reads — 80 percent of gen5 x16 peak, beating nvme staging across kv-relevant block sizes — ACM HotStorage — https://dl.acm.org/doi/10.1145/3837053.3837356
- Grade: A (peer-reviewed, real Marvell Structera hardware, head-to-head with 4x Gen5 NVMe)
- Bucket: cxl-memory. A CXL memory expander driving PCIe P2P transfers directly against GPU HBM reaches ~51 GB/s reads and ~29 GB/s writes — substantially above NVMe-backed GPUDirect Storage for blocks up to 1MB, the range covering KV-cache staging. CXL is emerging as the staging tier between HBM and NVMe for inference memory expansion.
