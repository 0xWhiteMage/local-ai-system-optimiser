# Wave: entry 5198 (2026-12-26)

## 5198. llama 70b kv cache costs 320kb per token making 32k context 10.7gb per sequence and two concurrent long sequences fatal on production cards — production measurement — https://dev.to/dave_mille/gpustack-with-vllm-in-production-pinning-kv-cache-before-the-oom-finds-you-84m

- Grade: B+ (production incident measurement)
- Bucket: kv-evidence. The kv arithmetic production validated: context memory is per-sequence times concurrency making capacity planning exact arithmetic — validated replicated.
