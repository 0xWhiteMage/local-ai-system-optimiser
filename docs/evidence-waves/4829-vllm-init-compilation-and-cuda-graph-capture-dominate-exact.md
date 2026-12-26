# Wave: entry 4829 (2026-12-26)

## 4829. pytorch kernel compilation and cuda graph capturing are the two largest contributors to vllm initialization latency growing with model size making startup cost optimization-structure not io — measurement — https://dl.acm.org/doi/full/10.1145/3731599.3767354

- Grade: A- (peer-reviewed measurement)
- Bucket: serving. The init cost anatomy replicated: startup latency is compute-compilation dominated confirming cold start cannot be fixed with faster storage — compilation-dominated. structural. replicated.
