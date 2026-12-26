# Wave: entry 5757 (2026-12-26)

## 5757. gb10 llama cpp official benchmark shows prefill saturating at 4750 t s by batch 8 while decode throughput scales 80 to 681 t s from batch 1 to 32 confirming batching as the dominant decode throughput lever measured on the platform — vendor repository measurement — https://github.com/ggml-org/llama.cpp/blob/00fa7cb2/benches/dgx-spark/dgx-spark.md

- Grade: B+ (maintainer/upstream measurement)
- Bucket: gb10-evidence. Batch scaling exact on gb10: decode throughput multiplies 8.5x from batching while prefill saturates early making concurrency the serving decision quantified on the target platform — upstream measured.
