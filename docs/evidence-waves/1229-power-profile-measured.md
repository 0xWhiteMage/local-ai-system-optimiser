# Wave: entry 1229 (2026-12-24)

## 1229. power profile costs 34-36 percent decode and 67-120 percent prefill on framework 13; memory controller clocks up with performance — measured profile comparison — https://blog.mfilipe.eu/post/local-llm-performance-framework13/
- Grade: B+ (controlled same-session profile comparison, repeated runs with variance)
- Bucket: power-profiles. Direct power-profile measurements on Ryzen AI HX 370: performance versus power-saver gains +36% decode and +120% prefill on dense models — and the mechanism is not just CPU/GPU frequency: the memory controller itself clocks up under the performance profile. Benchmarking on battery measures the governor, not the hardware. Cross-supports the cpugov evidence base with a memory-clock pathway.
