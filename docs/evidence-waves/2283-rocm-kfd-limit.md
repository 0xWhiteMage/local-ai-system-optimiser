# Wave: entry 2283 (2026-12-25)

## 2283. rocm kfd memory limit constrains context size versus vulkan: 13.1 gib default cap counts pinned host buffers — vulkan holds 1.17-2.27x more tokens — measured — https://doi.org/10.5281/zenodo.21364832
- Grade: B+ (controlled measurement)
- Bucket: amd-inference. A hidden backend constraint: rocm's kernel-fusion-driver memory accounting caps usable memory below system capacity — the backend choice affects maximum context, not just speed. Capacity and performance trade across backends in non-obvious ways. Backend selection keeps acquiring dimensions — evidence strongly supports leaving it to users with full information.
