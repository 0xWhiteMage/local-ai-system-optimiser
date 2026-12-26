# Wave: entry 3341 (2026-12-26)

## 3341. prefix-aware attention kernels exploiting shared system prompts across tenants speed up attention 3.2-4.8x for 1024-4096 token system prompts — measurement — https://aclanthology.org/2024.acl-long.623/

- Grade: A (peer-reviewed measurement)
- Bucket: serving. The shared-prefix kernel optimization quantified: multi-tenant serving with common system prompts has a structural advantage — attention can be computed once across tenants. Another mechanism making agentic workloads cheaper in multi-tenant serving than isolation suggests: the shared prefix is compute that need not repeat.
