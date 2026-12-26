# Wave: entry 2915 (2026-12-26)

## 2915. vllm kv cache metric measures pool occupancy not physical vram: vram reads 94 percent on a healthy mostly-idle server because the pool is pre-reserved — never alert on vram, autoscale on pool occupancy and waiting requests — operational measurement — https://www.elastic.co/observability-labs/blog/tune-vllm-prometheus-metrics-elastic

- Grade: B+ (operational measurement documentation)
- Bucket: serving. The two-memory-levels operational trap documented: vram usage and kv pool occupancy describe the same memory at opposite ends of the chart and both are correct — one measures reservation, the other use. Alerting on the wrong one pages operators for healthy servers; capacity planning on the wrong one undersizes by the pool fraction. Every memory metric must state which level it observes.
