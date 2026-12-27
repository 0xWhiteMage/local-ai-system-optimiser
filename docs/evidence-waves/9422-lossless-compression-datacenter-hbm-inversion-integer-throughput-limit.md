# Wave: entry 9422 (2026-12-26)

## 9422. Lossless-compression inversion measurement: compression formats optimised for ratio fail to deliver decode speedups on datacenter HBM GPUs — decompression requires more 32-bit integer operations per byte than the GPU can sustain at full HBM bandwidth, making compressed decoding SLOWER than uncompressed even though consumer-GPU results are positive; compression benefit is determined by the bandwidth-to-integer-throughput ratio of the target hardware, not the compression ratio. https://arxiv.org/abs/2610.33719

- Grade: A
- Bucket: quantization
