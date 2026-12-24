# Wave: entry 1091 (2026-12-24)

## 1091. nvidia 590 driver limited CUDA apps to P2 pstate; 595 unlocks P0 with idle-power cost — treeru benchmark — https://treeru.com/en/blog/nvidia-driver-595-blackwell-upgrade
- Grade: B+ (controlled before/after driver upgrade measurement on production inference server)
- Bucket: driver-versions. Driver 595.58.03 (production branch, March 2026) lets CUDA applications reach P0 pstate — 590 capped them at P2 — with a measured +1.6% single-inference TPS, at the cost of the GPU holding P0 when idle; also fixed a Blackwell tensor-memory illegal access. Driver version is a pstate-policy variable invisible to userspace tuning.
