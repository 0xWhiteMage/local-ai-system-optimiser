# Wave: entry 1343 (2026-12-24)

## 1343. gcc 14 libgomp sets spin count to 1 on hybrid intel: every openmp barrier becomes a futex sleep — 30-45 percent decode slowdown, environment-variable fix — llama.cpp investigation — https://github.com/ggml-org/llama.cpp/issues/31516
- Grade: A- (root-caused toolchain investigation with controlled measurements)
- Bucket: toolchain. A pure-software silent regression: GCC 14+ detects hybrid x86 and sets OpenMP spin count to 1 — tuned on SPEC but catastrophic for inference, because ggml crosses thousands of barriers per token and each becomes a futex sleep/wake. CPU decode drops 30-45%; GOMP_SPINCOUNT=300000 or OMP_WAIT_POLICY=active restores it. Release binaries bundling older libgomp are unaffected — the same binary can benchmark differently across distros purely through toolchain version. Environment-level fix, engine-adjacent but OS/toolchain-owned.
