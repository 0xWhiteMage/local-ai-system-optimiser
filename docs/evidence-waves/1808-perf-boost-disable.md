# Wave: entry 1808 (2026-12-25)

## 1808. vendor mitigation exists for the parking tax: CUDA_DISABLE_PERF_BOOST=1 added in driver 580 series to prevent idle-context clock boosting — controlled evaluation on h100 and a100 — parking tax follow-up — https://arxiv.org/html/2605.23918
- Grade: A (controlled dose-response, vendor mechanism evaluated)
- Bucket: gpu-power. The idle parking tax now has a vendor-provided off switch validated under controlled measurement — a process-environment variable, meaning it is engine/deployer-owned rather than OS-owned. Inference servers that idle between requests can set it in the service environment without any system mutation. The dose-response design confirms the tax scales with vram allocation only through the context, matching the consolidation-not-footprint conclusion.
