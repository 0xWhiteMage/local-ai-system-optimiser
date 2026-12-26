# Wave: entry 5957 (2026-12-26)

## 5957. upstream issue documents python garbage collection pausing vllm frontend 200 to 400 milliseconds when startup heap is not frozen making runtime gc behavior a tail latency hazard requiring explicit heap freezing in serving deployments — upstream documented issue — https://github.com/vllm-project/vllm/issues/75130

- Grade: B+ (upstream documented issue)
- Bucket: linux-evidence. Runtime gc interference quantified: hundreds of milliseconds stalls from python collection making runtime configuration part of host quietness for latency critical serving — runtime interference evidence.
