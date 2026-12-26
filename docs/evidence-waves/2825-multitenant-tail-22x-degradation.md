# Wave: entry 2825 (2026-12-26)

## 2825. multi-tenant colocation degrades memcached tail latency 22x at matched throughput and batch completion 3-5x: performance prediction becomes extremely difficult — measurement — https://doi.org/10.1145/3472883.3486997

- Grade: A- (peer-reviewed measurement)
- Bucket: virtualization. The colocation tax quantified: neighbors cost orders of magnitude in tail latency even when average throughput holds — which is why single-tenant benchmarks cannot predict multi-tenant reality. Resource estimation in shared environments is intrinsically unreliable: the variance is the environment, not the workload. Inference on shared hosts carries this tax invisibly.
