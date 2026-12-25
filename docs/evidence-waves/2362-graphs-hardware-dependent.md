# Wave: entry 2362 (2026-12-25)

## 2362. cuda graphs benefit is hardware-dependent: positive on h100 where launch tax dominates, null on l4 where bandwidth binds — mechanism isolation experiment — https://arxiv.org/html/2605.30571
- Grade: A- (controlled mechanism isolation)
- Bucket: gpu-inference. The cuda-graph question answered conditionally with unusual rigor: the benefit exists exactly where launch overhead dominates and vanishes where bandwidth dominates. Faster hardware benefits more because bandwidth-headroom exposes launch tax. Neither universal speedup nor universal null — hardware-dependent by mechanism. Explains the conflicting literature: both sides measured different hardware.
