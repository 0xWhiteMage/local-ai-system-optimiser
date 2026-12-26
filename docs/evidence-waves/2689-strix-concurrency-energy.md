# Wave: entry 2689 (2026-12-26)

## 2689. strix halo serving concurrency measured with power telemetry: 4 slots cut median ttft 9.17 to 0.73 seconds, 138 percent aggregate gain, electricity per million tokens 0.247 to 0.090 eur — single user only 2.7 percent faster — controlled measurement — https://www.pondhouse-data.com/blog/strix-halo-llama-cpp-local-ai-tuning

- Grade: B+ (controlled measurement with power telemetry)
- Bucket: serving-architecture. The concurrency arithmetic quantified end-to-end on Strix Halo: batching is nearly free energy-wise because processor power barely changes while throughput multiplies — cost per token falls 63 percent. But the single-user experience barely improves (2.7 percent), and at 8 slots each answer comes through more slowly: concurrency is a team-serving optimisation, not a single-user one. kv-unified versus fixed per-slot allocation is the difference between rejecting and serving long documents. Engine-owned configuration, but the energy-per-token measurement methodology (250ms package power sampling) is directly reusable.
