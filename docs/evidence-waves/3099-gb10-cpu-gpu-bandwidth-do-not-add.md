# Wave: entry 3099 (2026-12-26)

## 3099. cpu and gpu concurrent memory access on gb10 sums to 223-229 gb/s, no more than the gpu alone: one dram one bandwidth budget — the shared pool cannot be double-counted — target hardware microbenchmark — https://arxiv.org/abs/2612.15161

- Grade: B+ (measured on target GB10 hardware)
- Bucket: gb10-cluster. The contention ceiling measured on target hardware: cpu-side work during inference directly subtracts from gpu bandwidth — system quietness is decode performance on unified memory, quantified at the fabric level. Replicates the cpu-interference finding with the mechanism nailed: it is a zero-sum bandwidth budget. Validates treating background activity as decode-costly on gb10.
