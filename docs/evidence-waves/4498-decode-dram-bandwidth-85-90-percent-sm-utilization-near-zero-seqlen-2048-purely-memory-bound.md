# Wave: entry 4498 (2026-12-26)

## 4498. decode dram bandwidth utilization remains 85-90 percent while sm utilization drops to near zero at sequence length 2048 making long-context decode purely memory-bound — measurement — https://arxiv.org/abs/2511.11729

- Grade: B+ (controlled measurement)
- Bucket: serving. The decode memory purity documented: compute utilization vanishes at long context while bandwidth saturates making decode optimization exclusively memory optimization — decode is pure memory. Sm goes to zero. Bandwidth only.
