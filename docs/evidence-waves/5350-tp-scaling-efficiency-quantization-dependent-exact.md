# Wave: entry 5350 (2026-12-26)

## 5350. tensor parallel scaling retains 93 percent throughput at q8 but only 52 percent at q2 because small shards expose communication overhead making quantization level a distributed serving variable — controlled measurement — https://github.com/ml-explore/mlx/discussions/3300

- Grade: A- (controlled measurement)
- Bucket: mac-evidence. The quant tp interaction: aggressive quantization degrades multi node scaling making distributed inference favor larger quants — measured.
