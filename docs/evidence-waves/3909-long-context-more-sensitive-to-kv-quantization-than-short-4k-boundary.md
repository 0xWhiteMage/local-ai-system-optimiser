# Wave: entry 3909 (2026-12-26)

## 3909. long context tasks over 4k tokens are more sensitive to kv cache quantization than short ones with most models losing significantly at kv8 where short-context was lossless: quantization risk scales with context length — measurement — https://proceedings.mlr.press/v235/li24bb.html

- Grade: A (icml measurement)
- Bucket: kv-cache. The context-length interaction quantified: quantization decisions validated at short context silently break at production lengths — kv compression evaluation must happen at deployment-representative lengths. Short-context benchmarks understate quantization cost. Validation length is a validity variable.
