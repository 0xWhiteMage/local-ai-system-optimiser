# Wave: entry 9703 (2026-12-26)

## 9703. Cross-platform demonstration on Intel and AMD DDR5 and HBM2E systems: memory bandwidth regulation assumes high aggregate bandwidth implies high interference, but the Single-Bank Attack induces slowdowns over THREE ORDERS OF MAGNITUDE on memory-intensive victims including LLM decode while consuming less than 1 GB/s — by concentrating writes on one bank, forcing persistent row conflicts and write draining that collapse memory service rate. Bandwidth-centric isolation is fundamentally flawed: interference is a function of access pattern geometry, not volume, so bandwidth quotas cannot protect co-located inference. Multi-tenant LLM serving on shared memory has an unmitigated denial-of-service surface invisible to bandwidth monitoring. https://arxiv.org/abs/2611.16189

- Grade: A
- Bucket: security-privacy
