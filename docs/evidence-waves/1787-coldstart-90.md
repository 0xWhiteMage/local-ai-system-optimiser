# Wave: entry 1787 (2026-12-25)

## 1787. cold start is 90 percent not weight loading: compilation 24.4s, engine init 17.2s, kv profiling 12.6s, process start 7.5s versus 6.9s of weight loading in a 74.3s cold start — serverless llm measurement — https://arxiv.org/html/2611.16180
- Grade: A (systematic breakdown measurement)
- Bucket: serving-reliability. Optimizing model-load speed addresses less than 10% of cold start — the compilation/init/profiling phases dominate and are model-identical across servers, hence shareable. Warm-up benchmarking artifacts: the first requests after startup measure compilation state, not steady state — corroborating the 90-second mystery utilization from the rtx soak test with the phase breakdown.
