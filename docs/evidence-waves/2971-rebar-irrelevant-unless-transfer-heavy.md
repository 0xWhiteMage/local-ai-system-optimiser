# Wave: entry 2971 (2026-12-26)

## 2971. resizable bar is irrelevant for load-and-decode inference because the bus is barely touched after loading: platform capability mistaken for benchmark result — matters only for offload and model-swapping workloads — measurement analysis — https://ai.jakubjirak.com/p/gpu-resizable-bar-local-llm

- Grade: B+ (measurement analysis)
- Bucket: gpu. The capability-versus-benefit confusion documented: rebar helps exactly when pcie traffic exists during inference — offload layers, model swapping, host-gpu memory sharing — and does nothing for resident decode. Validates the project prohibition on automating rebar/vbios changes: the benefit case is workload-conditional and the change is firmware-level. Feature presence in driver output is not evidence of benefit.
