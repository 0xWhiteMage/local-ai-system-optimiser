# Wave: entry 3071 (2026-12-26)

## 3071. hopper fp8 tensor cores lose accumulation precision at contraction dimensions over 100k: fp8 kv accuracy collapsed 91 to 13 percent on long-context tasks — a hardware-level issue documented by the vendor — https://vllm-project.github.io/2026/04/22/fp8-kvcache.html

- Grade: A (vendor documentation)
- Bucket: kv-cache. The vendor-documented hardware bug behind the fp8 long-context collapse: documented fp32 accumulation does not happen in practice at large contraction dimensions — the accuracy cliff is silicon, not software. Explains why the same configuration works at short context and fails at long: precision loss scales with sequence length. Long-context fp8 deployments require the two-level accumulation fix.
