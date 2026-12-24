# Wave: entry 1477 (2026-12-24)

## 1477. cuda graph creation cost grows linearly with node count then nonlinearly past 2500 nodes: graph capture is itself an overhead to amortize — kernel batching measurement — https://arxiv.org/pdf/2501.09398
- Grade: B+ (controlled measurement)
- Bucket: gpu-mechanics. CUDA graphs have their own cost curve: creation time grows linearly with graph nodes to ~2500 then degrades nonlinearly — graphs must amortize their construction across enough iterations to pay off. Explains part of the earlier negative result that CUDA graphs HURT 25% of workloads: short or varying workloads never amortize the capture cost.
