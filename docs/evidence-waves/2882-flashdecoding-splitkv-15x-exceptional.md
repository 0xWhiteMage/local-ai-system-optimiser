# Wave: entry 2882 (2026-12-26)

## 2882. flash decoding split-kv upstream: up to 15x improvement in exceptional cases — parallelize across kv length when batch-head parallelism insufficient — upstream fa3 measurement — https://github.com/Dao-AILab/flash-attention/pull/1236

- Grade: A- (upstream measurement)
- Bucket: decode-physics. The decode-attention parallelization fix upstream: single-request decode has too little parallelism to fill the gpu — splitting the kv dimension creates it. Kernel-level parallelism determines whether memory bandwidth is even reachable: the bandwidth ceiling means nothing if the kernel cannot generate enough parallel loads. Decode speed is a parallelization question before it is a bandwidth question.
