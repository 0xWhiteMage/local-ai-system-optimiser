# Wave: entry 1194 (2026-12-24)

## 1194. multi-partition numa gpu placement: 1.64x latency difference between default and ideal configurations — kernel characterization — https://ar5iv.labs.arxiv.org/html/2607.28824
- Grade: A (peer-reviewed, memory-trace methodology with cycle-level simulation)
- Bucket: numa-gpu. Multi-partition GPU characterization across weight projection, MoE and attention kernels: data-sharing patterns split into global/partial/private categories requiring different placement strategies, and cycle-level simulation shows 1.64x latency between default and ideal placement. As GPUs become NUMA internally, placement-aware scheduling becomes a first-order kernel concern — GPU-NUMA is arriving as an architecture trend.
