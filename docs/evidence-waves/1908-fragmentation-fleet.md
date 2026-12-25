# Wave: entry 1908 (2026-12-25)

## 1908. memory fragmentation measured across 248 production machines over 7 days: reclamation under memory pressure is itself a major fragmentation source — the cure worsens the disease — fleet measurement — https://arxiv.org/html/2401.03523
- Grade: A (fleet-scale measurement study)
- Bucket: memory-management. The fragmentation feedback loop documented at fleet scale: memory pressure triggers reclaim, reclaim fragments memory, fragmentation makes future allocations slower and less successful. Hugepage fault latency is 105x base-page latency in unfragmented memory due to zeroing cost, falling to 2.1x when fragmented because allocations fall back — hugepages can be a latency regression mechanism even when successfully allocated. The dynamics are self-reinforcing, which is why point-in-time measurements mislead.
