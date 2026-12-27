# Wave: entry 6552 (2026-12-26)

## 6552. measured llama cpp results on gb10 find decode dropping 26 to 51 percent at 32k context with sliding window models degrading least and full attention most while bf16 kv at 128k ranges 1 to 40 gb across architectures — controlled measurement — https://gpuwerk.com/dgx-spark/guides/dgx-spark-long-context/

- Grade: B+ (controlled measurement)
- Bucket: memory evidence: attention architecture determines kv memory 40x at long context making model selection the dominant memory decision — memory evidence.
