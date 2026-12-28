# Wave: entry 9897 (2026-12-26)

## 9897. dLLMSlice serving analysis for diffusion LLMs on A100 and L40S: inference alternates expensive full-context Refresh operations with lightweight Reuse steps, and temporal GPU sharing causes Reuse to stall behind long Refreshes — head-of-line blocking inside a single model. Spatial isolation mitigates blocking but non-preemptible Refresh limits idle-resource reclamation and delays higher-priority work. Layer-granular Refresh execution enables preemption and SM reallocation without recomputing completed layers: capacity improves 7-30 percent at 80 percent SLO attainment and goodput 15-45 percent under high load. The blocking cost of coarse-grained GPU sharing is structural: when two phases of the same workload share a device temporally, the long phase stalls the short one regardless of priority. Sharing granularity, not sharing policy, is the binding constraint — preemption granularity below the kernel level recovers most of the loss. https://arxiv.org/abs/2612.13541

- Grade: A-
- Bucket: memory-hierarchy
