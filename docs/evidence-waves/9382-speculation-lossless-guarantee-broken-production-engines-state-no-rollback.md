# Wave: entry 9382 (2026-12-26)

## 9382. Speculation correctness violation confirmed in production engines: the lossless guarantee assumes logits processors receive the correct prefix and state per verification position, but testing of Transformers and llama-cpp-python releases finds processors read unverified drafts or advance state without rollback — a 60.26-percentage-point lower bound on first-token probability difference between ordinary and prompt-lookup decoding. Speed-preserving speculation is not distribution-preserving in real deployments. https://arxiv.org/abs/2611.04042

- Grade: A
- Bucket: speculation
