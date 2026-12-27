# Wave: entry 6611 (2026-12-26)

## 6611. controlled measurement finds cpu decode outperforming integrated gpu decode at short context on uma hardware because both read the same memory controller while the cpu avoids driver overhead with the gpu winning only compute dense prefill 4x making engine choice stage dependent — controlled measurement — https://github.com/JHKNcz/igpu-llm-bench/blob/main/FINDINGS.md

- Grade: B+ (controlled measurement)
- Bucket: engine evidence: integrated gpu decode slower than cpu on shared memory systems making gpu offload beneficial only for compute bound stages — engine evidence.
