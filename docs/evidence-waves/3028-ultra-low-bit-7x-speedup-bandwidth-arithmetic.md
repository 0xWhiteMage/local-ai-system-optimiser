# Wave: entry 3028 (2026-12-26)

## 3028. optimized 2-bit inference kernels deliver up to 7x speedup over 16-bit inference on ai-pc cpus: ultra-low-bit quantization converts bandwidth-bound decode into compute-bound work — measurement — https://arxiv.org/pdf/2508.06753v1.pdf

- Grade: A- (peer-reviewed measurement)
- Bucket: quantization. The extreme-quantization payoff quantified: at 1-2 bits the bytes-per-token shrinks so far that decode stops being memory-bound — the entire physics of the workload changes. Ultra-low-bit is a different regime where cpu compute matters again. Validates the byte-reduction model as the master decode variable: quantization depth is the strongest lever that exists.
