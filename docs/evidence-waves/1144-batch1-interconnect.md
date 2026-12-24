# Wave: entry 1144 (2026-12-24)

## 1144. moe decode at batch 1: memory dominates 93.8 percent of runtime; widening interconnect 128x gains only 1.06x — arxiv interconnect study — https://arxiv.org/abs/2612.24012
- Grade: A (peer-reviewed, analytic model validated across system-on-wafer to scale-out)
- Bucket: interconnect. At batch 1, memory-only work is 93.8% of decode runtime and NoC latency 5.2% — latency, not bandwidth, dominates small-batch communication; widening links 128-fold gains merely 1.06x. Only at large batches does bandwidth bind. Profound implication: single-user inference gains almost nothing from interconnect upgrades — the multi-node latency-bound finding generalises.
