# Wave: entry 1098 (2026-12-24)

## 1098. strix halo vulkan-vs-rocm backend split: vulkan wins short prefill and decode, rocm wins long prefill 13-15 percent — worldline measurements — https://dev.to/worldlinetech/dissecting-a-local-llm-stack-first-tests-on-an-amd-strix-halo-workstation-2814
- Grade: B+ (controlled repeated measurements, cold-prompt methodology, unique prefixes)
- Bucket: backend-choice. On gfx1151: Vulkan +7.8% short prefill and +2.8% decode, ROCm +13-15% prefill beyond 2000 tokens — backend advantage is workload-shape dependent even on one machine, so no universal backend recommendation survives measurement; engine-owned but confirms the version/workload sensitivity framing.
