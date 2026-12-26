# Wave: entry 5794 (2026-12-26)

## 5794. llama cpp numa mirror duplicates model weights per numa node eliminating cross socket traffic by trading memory capacity for bandwidth locality making numa remediation engine owned not os owned — upstream implementation documented — https://github.com/ggml-org/llama.cpp/pull/16000

- Grade: B+ (upstream implementation)
- Bucket: numa-evidence. Numa remediation ownership confirmed: engines mirror weights across nodes making host topology tuning redundant for engine aware workloads — numa read only posture validated upstream.
