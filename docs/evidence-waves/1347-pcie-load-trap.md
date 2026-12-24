# Wave: entry 1347 (2026-12-24)

## 1347. paper pcie bandwidth overstates model-load speedup 6x: 15.75x link ratio yields only 2.6x measured — loading never saturates the link — measured crossover analysis — https://ariaki.me/en/blog/model-load-time-pcie-paper-vs-measured
- Grade: B (controlled paired measurement with verified link states)
- Bucket: pcie. The PCIe paper-bandwidth trap quantified for model loading: a 15.75x link-bandwidth ratio produced only 2.6x measured load-time improvement (1.88 vs 0.72 GB/s) — the transfer pipeline, not the link, bottlenecks model loads. Also confirmed the slot-vs-card link-width trap: three different slots all linked at x4 because the CARD was the limit. Real bandwidth is min(slot, card, generation) — corroborating the doctor's link-width detection premise.
