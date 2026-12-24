# Wave: entry 1459 (2026-12-24)

## 1459. memory fragmentation is often irreparable: reclaim-induced fragmentation worsens up to an order of magnitude even when a quarter of memory is periodically freed — 248-machine week-long study — https://arxiv.org/pdf/2401.03523
- Grade: A (large fleet measurement, 7-day instrumentation)
- Bucket: fragmentation. Fragmentation is a ratchet: memory-reclamation events break up homogeneous regions and the fragmentation is often irreparable even when 1/4 of memory is periodically freed — freed pages get absorbed by file cache before they can merge. Hugepage availability degrades monotonically on long-running systems under pressure: the allocation-order decay continues with production-grade evidence.
