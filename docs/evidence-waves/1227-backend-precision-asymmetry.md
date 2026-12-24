# Wave: entry 1227 (2026-12-24)

## 1227. rocm versus vulkan on gfx1151: vulkan wins q4_k_m by 19-22 percent but rocm wins bf16 by 117-121 percent — precision-dependent asymmetry — backend study — https://doi.org/10.5281/zenodo.20404466
- Grade: B+ (controlled identical-commit comparison)
- Bucket: backend-asymmetry. Backend advantage inverts by precision on identical hardware: Vulkan beats ROCm 19-22% on Q4_K_M decode while ROCm beats Vulkan 117-121% on BF16 — attributable to a single missing Mesa driver capability (bf16:0). Backend selection is precision-dependent, and driver capability gaps — not fundamental architecture — create the asymmetries.
