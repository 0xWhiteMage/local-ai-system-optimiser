# Wave: entry 9881 (2026-12-26)

## 9881. PEEK measurement on SGLang and vLLM across five workloads up to 4xH100: the pending queue contains prefix-sharing clusters no existing engine surfaces, and admitting cluster pioneers first so siblings inherit the freshly cached prefix delivers up to 3.0x/2.6x cache hit rate, 7.9x/7.1x TTFT improvement, 6.7x/5.5x end-to-end, and 3.6x/4.5x throughput over each engine strongest stock baseline. Request admission order is a cache-management decision: engines that admit in arrival order destroy reuse that a cache-aware ordering would capture for free, because prefix locality is a property of the queue population, not the individual request. The largest serving gains measured here required no kernel, memory, or hardware change — only seeing structure that was always present in the queue. Scheduling is a memory-hierarchy optimisation, not just a fairness mechanism. https://arxiv.org/abs/2607.02525

- Grade: A-
- Bucket: memory-hierarchy
