# Wave: entry 2827 (2026-12-26)

## 2827. decode arithmetic intensity is 1/295 of the h100 ridge point: no kernel-level improvement can raise compute utilization above a fraction of one percent — kv reads never share across batch so attention intensity is batch-invariant — formal analysis — https://arxiv.org/abs/2609.30854

- Grade: A (formal analysis, peer-reviewed)
- Bucket: decode-physics. The decode memory wall in closed form: batch-of-one bf16 decode operates at 0.3 percent of the compute ridge — utilization improvements are physically impossible, not merely hard. And batching rescues only the weight side: kv bytes scale exactly with attention flops so long-context attention stays memory-bound at any batch. Compute-utilization dashboards during decode are measuring a physical impossibility.
