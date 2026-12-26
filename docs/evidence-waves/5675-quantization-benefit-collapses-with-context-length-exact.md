# Wave: entry 5675 (2026-12-26)

## 5675. quantization decode advantage collapses with context length — q2 is 4.5x faster than f16 at 1000 tokens but only 1.7x at 128000 because fp16 kv cache dominates bandwidth at long context making weight quantization increasingly irrelevant exactly where memory matters most — systematic measurement 276 runs m3 ultra — https://github.com/ml-explore/mlx/discussions/3209

- Grade: B+ (controlled systematic measurement, MLX maintainer community)
- Bucket: quantization-evidence. The quant context inversion exact: weight quantization benefits fade as kv cache dominates making quantization a short context optimization primarily — measured systematically.
