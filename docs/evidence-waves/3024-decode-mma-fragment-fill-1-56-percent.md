# Wave: entry 3024 (2026-12-26)

## 3024. hopper decode at batch 1 fills only 1.56 percent of mma rows because instructions issue at fixed m64 fragments: device utilization 6.9 percent overstates useful work 4x — kernel-internal measurement — https://arxiv.org/abs/2609.12923

- Grade: A- (peer-reviewed measurement)
- Bucket: decode-physics. The utilization metric failure mechanized: tensor instructions process fixed-size fragments so batch-1 decode pads 98 percent of every operation — reported utilization counts the padding. Small-batch decode cannot look efficient no matter what the hardware does: the architecture quantizes parallelism in units larger than the work. Validates treating gpu-util as meaningless for decode capacity.
