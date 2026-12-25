# Wave: entry 2250 (2026-12-25)

## 2250. chunked prefill chunk size is a latency-throughput tradeoff parameter: sizes from disabled to 2048 tokens produce different slo attainment — comparative measurement — http://pinnaclepubs.com/index.php/JSISI/article/download/1068/1010/3091
- Grade: B+ (comparative measurement)
- Bucket: serving-config. The chunk-size tradeoff mapped: smaller chunks protect decode latency but cost prefill throughput; larger chunks reverse it. Optimum depends on the slo structure and traffic mix — yet another serving knob whose correct value is workload-determined. Reinforces the no-universal-configuration pattern in the serving layer specifically.
