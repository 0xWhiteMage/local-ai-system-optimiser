# Wave: entry 1715 (2026-12-24)

## 1715. apple silicon distributed inference: stock mlx.distributed peaks 1556 mib host swap on dense models while optimised pipeline scheduling holds 455 mib — minimesh measurement — https://arxiv.org/abs/2612.03838
- Grade: A- (controlled multi-trial measurement)
- Bucket: apple-unified-memory. Swap consumption is a first-class capacity metric on Apple clusters: stock scheduling spills over a gigabyte to swap even when the model theoretically fits, and pipeline scheduling alone recovers most of it. Corroborates the wired-limit design from the distributed side — memory pressure, not compute, is the binding constraint, and scheduling policy decides whether the OS is forced into swap at all.
