# Wave: entry 9987 (2026-12-26)

## 9987. Live 6,000-request trial of edge-routing for LLM serving on consumer GPUs: standard schedulers using static token counts or rolling latency averages misroute 84.9 percent of requests, triggering unpredictable KV-cache and weight-allocation spikes that saturate edge VRAM and crash with out-of-memory failures. Text-STRUCTURE features — a 16-dimensional linguistic vector with gradient-boosted escalation prediction evaluated against a dynamic latency-telemetry threshold — reduce the misroute fraction to 8.7-9.5 percent, an order of magnitude improvement, by routing BEFORE any edge GPU memory is allocated. Memory-demand prediction requires content features, not size features: statistically rigid text forces expensive multi-model escalation regardless of length, so length-based capacity planning fails exactly where the text is hardest. Edge GPU stability is a routing-prediction problem, and the predictive signal is linguistic structure invisible to length and latency telemetry. https://arxiv.org/abs/2607.04951

- Grade: A-
- Bucket: memory-hierarchy
