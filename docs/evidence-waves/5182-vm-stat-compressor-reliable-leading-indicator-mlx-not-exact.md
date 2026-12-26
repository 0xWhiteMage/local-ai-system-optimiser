# Wave: entry 5182 (2026-12-26)

## 5182. vm stat compressor and swap usage are reliable leading memory pressure indicators while mlx internal counters are not making os telemetry the correct monitoring layer — upstream issue — https://github.com/ml-explore/mlx/issues/3896

- Grade: B+ (upstream documented)
- Bucket: macgpu-evidence. The monitoring hierarchy confirmed: os-level memory telemetry beats framework counters for pressure detection — validated replicated.
