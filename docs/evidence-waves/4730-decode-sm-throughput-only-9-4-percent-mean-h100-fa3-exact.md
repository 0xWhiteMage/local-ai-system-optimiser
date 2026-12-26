# Wave: entry 4730 (2026-12-26)

## 4730. dense decode sm throughput averages only 9.4 percent on h100 with fa3 ranging 3.4-23.9 percent growing with kv working set confirming decode compute utilization is single-digit even with optimal kernels — measurement — https://arxiv.org/abs/2609.12923

- Grade: B+ (controlled measurement)
- Bucket: gpu. The decode compute utilization floor: even the best kernels leave sm throughput at single digits making decode structurally launch-and-bandwidth limited not compute limited — 9.4% mean. kernel-independent. host optimization is the lever.
