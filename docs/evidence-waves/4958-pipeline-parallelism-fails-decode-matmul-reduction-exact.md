# Wave: entry 4958 (2026-12-26)

## 4958. pipeline parallelism fails to reduce decode matmul time unlike tensor parallelism because decode gemms are latency-bound making pp useless for decode-heavy scaling — measurement — https://dl.acm.org/doi/full/10.1145/3786335.3813165

- Grade: A- (peer-reviewed measurement)
- Bucket: serving-evidence. The parallelism phase split: tp reduces decode gemm time 0.614 to 0.359ms while pp barely helps making parallelization strategy phase-dependent — asymmetry measured. decode tp-only.
