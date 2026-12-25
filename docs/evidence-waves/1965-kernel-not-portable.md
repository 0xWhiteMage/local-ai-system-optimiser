# Wave: entry 1965 (2026-12-25)

## 1965. cross-platform attention performance needs autotuning: configurations valid on one platform are invalid or pessimal on the other — triton autotuned kernels beat flash_attn 2.3x in best cases — portability study — https://arxiv.org/html/2505.03780v2
- Grade: A- (controlled cross-platform measurement)
- Bucket: cuda-runtime. Kernel performance does not port across gpu vendors: optimal configurations differ so much that some valid nvidia configs are invalid on amd. Autotuning per-platform is required for portable performance — fixed kernel configurations are inherently vendor-specific. More evidence that inference performance is implementation-detail dominated, not hardware dominated.
