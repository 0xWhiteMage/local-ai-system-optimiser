# Wave: entry 3050 (2026-12-26)

## 3050. hardware profiling counters prove decode memory-bound: tensor cores active 16.6 percent while dram active 80.4 percent on a saturated server — independent instrument confirmation — production measurement — https://www.elastic.co/observability-labs/blog/tune-vllm-prometheus-metrics-elastic

- Grade: B (controlled production measurement)
- Bucket: decode-physics. The vendor-independent confirmation: dcgm profiling counters measure what gpu-util cannot — compute engines idle while memory works. Two independent instruments at two stack layers reach the same conclusion, crossing the hypothesis-finding boundary. Retires gpu utilization as a capacity metric with hardware-level evidence rather than inference.
