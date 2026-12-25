# Wave: entry 1825 (2026-12-25)

## 1825. batch-1 decode reaches only a fraction of bandwidth floors cross-gpu: measured memory floors across 44 cells show l4 hitting 0.778 while h100 manages 0.30 — memory-bound but not bandwidth-limited gap quantified — cross-gpu study — https://arxiv.org/html/2605.30571
- Grade: A- (systematic cross-hardware measurement)
- Bucket: hardware-reality. The batch-1 gap is gpu-size-dependent: bigger faster gpus are further from their bandwidth floor at batch 1, meaning the utilisation gap is worst exactly on the most expensive hardware. Small gpus saturate their bandwidth more easily — the efficiency frontier inverts by device class. Reinforces why batch-1 decode optimisations have bounded upside on datacenter hardware but real upside on consumer cards.
