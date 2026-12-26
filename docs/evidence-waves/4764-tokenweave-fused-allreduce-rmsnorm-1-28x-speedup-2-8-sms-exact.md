# Wave: entry 4764 (2026-12-26)

## 4764. fusing allreduce with rmsnorm using nvsharp multimem achieves up to 1.28x latency speedup on 8x h100 using only 2-8 sms making communication overhead partially removable at kernel level — measurement — https://proceedings.mlsys.org/paper_files/paper/2026/file/73ba81c7b25134a559c8a9c39ec1a4c3-Paper-Conference.pdf

- Grade: A- (peer-reviewed measurement)
- Bucket: serving. The communication mitigation proof: fused kernels beat even zero-communication baselines in some settings making tp overhead an engineering problem not physics — 1.28x available. kernel-level fix. not yet default anywhere.
