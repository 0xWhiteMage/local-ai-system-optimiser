# Wave: entry 2587 (2026-12-25)

## 2587. quantized kernel performance dominated by implementation details: in register dequantization worth 60 percent of peak, pipelining 41 percent — removal causes largest slowdowns — measurement — https://doi.org/10.1145/3774934.3786423
- Grade: A- (peer-reviewed measurement)
- Bucket: inference-architecture. Quantized inference speed is kernel implementation quality more than bitwidth: the same quantization format performs wildly differently depending on dequantization placement and pipelining. Decode speed comparisons across engines reflect kernel engineering, not format capability — replication of the implementation-dominated evidence in quantization.
