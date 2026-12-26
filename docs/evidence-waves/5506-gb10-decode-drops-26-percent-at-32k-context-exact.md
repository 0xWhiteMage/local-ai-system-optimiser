# Wave: entry 5506 (2026-12-26)

## 5506. gb10 decode drops from 83 to 62 tokens per second moving from empty to 32k context because kv cache reading adds to weight streaming making context depth a speed cost — reference measurement compilation — https://verdictbits.com/reviews/dgx-spark-benchmarks/

- Grade: B+ (reference measurement compilation)
- Bucket: gb10. The context decode cost exact: 32k context costs 26 percent decode speed on gb10 making long context a continuous tax — measured replicated.
