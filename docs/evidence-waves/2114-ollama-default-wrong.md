# Wave: entry 2114 (2026-12-25)

## 2114. ollama default speculative configuration makes writing slower than disabled: 50.0 versus 63.6 tok/s — defaults shipped wrong for common workloads — strix halo measurement — https://github.com/hogeheer499-commits/strix-halo-guide
- Grade: A- (controlled measurement, 55-test sweep)
- Bucket: serving-config. Engine defaults measured harmful: the speculative default pessimizes the exact workload it targets. Configuration audit of engine defaults is worth real throughput — and the correct answer is workload-dependent (coding vs prose differ). The engine-is-the-biggest-lever finding replicated: same weights 61 percent faster under llama.cpp vulkan than ollama.
