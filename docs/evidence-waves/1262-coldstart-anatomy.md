# Wave: entry 1262 (2026-12-24)

## 1262. cuda context initialization costs 500-800ms in serverless cold starts; dram-tier caching doubles nvme load bandwidth — flashserve cold start analysis — https://doi.org/10.1145/3795154.3795363
- Grade: A (peer-reviewed, measured cluster deployment)
- Bucket: cold-start. Serverless cold-start anatomy: CUDA context initialization alone costs 500-800ms — eliminable with pre-initialized container pools — and DRAM-tier caching at ~25 GB/s doubles NVMe RAID-0's 12-13 GB/s for model loading. Sub-second cold starts for 7B-class models are achievable; 70B needs 5.8s even optimized (49x better than object storage). Cold start is an engineering problem with measured per-component costs.
