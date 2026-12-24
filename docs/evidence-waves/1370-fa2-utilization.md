# Wave: entry 1370 (2026-12-24)

## 1370. flashattention-2 reaches only 35 percent utilization on h100: hardware-generation-specific kernel optimization unlocked 85 — fa3 analysis — https://proceedings.neurips.cc/paper_files/paper/2024/file/7ede97c3e082c6df10a8d6103a2eebd2-Paper-Conference.pdf
- Grade: A (peer-reviewed)
- Bucket: kernels. Kernel portability has a hidden tax: FlashAttention-2, optimal for Ampere, achieves only 35% utilization on H100 because it cannot exploit Hopper's asynchrony — generation-specific redesign (warp specialization, TMA overlap) reached 85%. Software written for the previous hardware generation silently strands most of the new silicon: upgrade-driven performance depends on kernel regeneration, not just hardware.
