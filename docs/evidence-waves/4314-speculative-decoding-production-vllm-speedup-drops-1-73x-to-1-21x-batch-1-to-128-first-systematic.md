# Wave: entry 4314 (2026-12-26)

## 4314. first systematic production-engine study of speculative decoding on vllm: speedup drops from 1.73x to 1.21x as batch grows 1 to 128 confirming inversion on production stack — measurement — https://arxiv.org/html/2601.11580v2

- Grade: A- (controlled measurement, production engine)
- Bucket: serving. The sd inversion replicated on production vllm: speculation benefits evaporate with batch size in real deployments not just research prototypes — inversion is production-real. Single-user technique confirmed. Batching kills speculation.
