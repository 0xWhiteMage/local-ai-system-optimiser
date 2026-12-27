# Wave: entry 9506 (2026-12-26)

## 9506. LLM serving security measurement: the most concerning failures arise from the serving layer — KV cache, batching, prefix sharing, speculative decoding, adapters, and multi-tenant scheduling create shared-state behaviour that emerges only under realistic concurrent workloads and is missed by standard model, safety, and API tests; greybox fuzzing of timed multi-request traces across vLLM and SGLang discovered 15 vulnerabilities including 2 CVEs spanning KV-cache isolation failures and cross-request performance interference, with silent output corruption confirmed by log-probability replay. Single-request testing cannot validate serving correctness. https://arxiv.org/abs/2605.11202

- Grade: A
- Bucket: security-privacy
