# Wave: entry 1654 (2026-12-24)

## 1654. fragmentation happens in the first hour, not with age: unmovable memory rises drastically within one hour then plateaus, and uptime correlation is essentially zero — contiguitas detail — http://www.cs.cmu.edu/~dskarlat/publications/contiguitas_isca23.pdf
- Grade: A (peer-reviewed)
- Bucket: memory-management. The uptime-fragmentation folk theory is measured dead: Pearson correlation 0.003 between uptime and free hugepages. Servers fragment within the first hour of workload execution and stay there. Rebooting does not buy a less fragmented future — the fragmentation equilibrium is workload-determined. Hugepage-dependent benchmarking must control for the fragmentation STATE, not uptime.
