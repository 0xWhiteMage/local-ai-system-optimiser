# Wave: entry 9413 (2026-12-26)

## 9413. Fleet provisioning analysis: fleets are provisioned for worst-case context lengths that the vast majority of requests never approach, wasting GPU capacity on idle KV-cache slots; the two-pool optimum faces a cost cliff where requests just above the routing boundary consume 8-42x more GPU capacity than requests just below it — capacity cost is discontinuous in context length, not gradual. https://arxiv.org/abs/2603.16514

- Grade: A-
- Bucket: memory-hierarchy
