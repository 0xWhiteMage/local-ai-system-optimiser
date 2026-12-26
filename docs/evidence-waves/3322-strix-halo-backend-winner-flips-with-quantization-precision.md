# Wave: entry 3322 (2026-12-26)

## 3322. vulkan beats rocm by 19-22 percent on q4km decode but rocm beats vulkan by 117-121 percent on bf16 decode on identical gfx1151 hardware: backend choice is quantization-dependent — measurement — https://doi.org/10.5281/zenodo.20404466

- Grade: B+ (controlled measurement)
- Bucket: amd-platform. The backend-selection precision interaction documented: quantization format determines which backend wins — there is no universal strix halo backend answer even for the same phase. Explains contradictory operator reports: they quantized differently. Engine-backend-quantization is a joint selection problem, replicating the workload-dependence pattern one level deeper.
