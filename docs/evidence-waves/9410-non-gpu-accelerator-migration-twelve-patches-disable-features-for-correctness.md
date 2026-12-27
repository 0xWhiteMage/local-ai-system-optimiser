# Wave: entry 9410 (2026-12-26)

## 9410. Non-GPU accelerator field study: deploying two large inference workloads on a 16-device Ascend 910 system required twelve source-level patches to the vendor inference plugin, disabling several high-throughput features to preserve numerical correctness, plus operational safeguards for recurring device-level failures — accelerator vendor features ship faster than their correctness validation, so peak-throughput configurations on non-CUDA hardware carry correctness risk by default. https://arxiv.org/abs/2607.08215

- Grade: A
- Bucket: correctness
