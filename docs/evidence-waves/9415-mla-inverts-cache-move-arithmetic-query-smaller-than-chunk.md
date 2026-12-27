# Wave: entry 9415 (2026-12-26)

## 9415. Cross-instance attention arithmetic inverted by MLA: compressing each token KV into one narrow latent vector makes a routed query row only ~1KB — smaller than the cache chunk it attends — so moving the query is often cheaper than moving the cache, inverting the reflex design of prior cross-instance KV systems; which primitive wins depends on fabric and request shape, requiring measurement not assumption. https://arxiv.org/abs/2606.01502

- Grade: A-
- Bucket: memory-hierarchy
