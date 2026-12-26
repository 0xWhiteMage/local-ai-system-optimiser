# Wave: entry 4748 (2026-12-26)

## 4748. hopper gmma instructions have fixed 64-row fragments so decode batches of 1-8 fill only 1.56-12.5 percent of each tensor core operation with the hardware padding the rest with zeros making decode waste architectural — measurement — https://arxiv.org/abs/2609.12923

- Grade: B+ (controlled measurement, instruction-level)
- Bucket: gpu. The decode waste mechanism exact: tensor core instructions physically cannot execute narrow gemms without padding making batch-1 decode structurally discard 87-98% of compute issue — hardware-fixed. padding waste. batching is the only fix.
