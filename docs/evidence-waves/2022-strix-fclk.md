# Wave: entry 2022 (2026-12-25)

## 2022. amd strix point default power policy halves inference throughput: fclk never ramps under memory-bound gpu load — power_dpm_force_performance_level high doubles tg 3.3 to 7.0 tok/s sustained — controlled measurement — https://github.com/ggml-org/llama.cpp/discussions/27051
- Grade: A- (controlled measurement with thermal soak validation)
- Bucket: amd-platform. Amd clock conservatism quantified on integrated silicon: the data-fabric clock stays at low power states during exactly the memory-bound workload inference is — the gpu reports 100 percent busy while starved. Setting performance level high doubles throughput sustainably (60-rep soak, thermals plateau). Reversible runtime sysctl, bounded downside (+18w). Backend-dependent though: rocm holds clocks without intervention, vulkan does not — so the benefit depends on the user's stack. Experimental-candidate shape: mutating, hardware-specific, measured upside, bounded downside.
