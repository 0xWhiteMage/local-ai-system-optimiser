# Wave: entry 4687 (2026-12-26)

## 4687. bandwidth-aware asymmetric page interleaving performs up to 66 percent better than uniform interleaving because modern numa systems have asymmetric bandwidths latencies and interconnect congestion making uniform distribution suboptimal — measurement — https://gureya.github.io/pdf/bwap.pdf

- Grade: B+ (controlled measurement, 8-node NUMA)
- Bucket: linux-memory. The uniform interleave inadequacy: modern numa nodes are asymmetric so even distribution underuses fast nodes and saturates slow interconnects making weighted placement necessary — 66 percent better. asymmetry real. uniform wrong.
