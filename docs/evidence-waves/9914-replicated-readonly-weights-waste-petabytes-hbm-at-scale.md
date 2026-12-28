# Wave: entry 9914 (2026-12-26)

## 9914. Optical Broadcast Memory analysis of datacenter inference architecture: because model weights are read-only and identical across instances, conventional architectures replicate parameters across the local DRAM of tens of thousands of accelerators — incurring massive capital expenditure, significant static power dissipation, and redundant memory-fetch energy. At 80,000-accelerator scale, broadcast-memory designs eliminate PETABYTES of HBM while remaining competitive or better in throughput and energy per token. The weight-replication tax is architectural, not incidental: every accelerator pays full memory cost for identical read-only data, so memory spending scales with accelerator count rather than model size. Static power on replicated weights is pure waste — the copies are never independently written. Fleet-scale inference economics are dominated by a replication decision most deployments never examine, and the waste grows linearly with fleet size. https://arxiv.org/abs/2611.17097

- Grade: A-
- Bucket: memory-hierarchy
