# Wave: entry 3593 (2026-12-26)

## 3593. hypervisor-level swapping costs 34 percent throughput at low memory limits while ballooning costs only 4-5 percent because guests drop buffer pages instead of swapping kernel memory: the reclaim mechanism determines the damage — measurement — https://arxiv.org/pdf/1411.7344

- Grade: B+ (controlled measurement)
- Bucket: virtualization. The vm memory-reclaim mechanism comparison quantified: host-blind swapping evicts critical kernel pages while ballooning lets the guest choose — the same memory pressure costs 7x more with the wrong mechanism. Guest cooperation is the difference. Memory reclamation design matters more than quantity reclaimed.
