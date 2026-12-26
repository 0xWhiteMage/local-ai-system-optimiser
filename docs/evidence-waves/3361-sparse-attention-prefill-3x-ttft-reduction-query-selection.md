# Wave: entry 3361 (2026-12-26)

## 3361. query-oriented kv selection achieves 3x ttft reduction and 5x attention speedup using 88 percent fewer kv pairs per evaluation while maintaining near-baseline accuracy — measurement — https://proceedings.iclr.cc/paper_files/paper/2026/file/760fe89b5a5e5792b33f23a2db1b9fbf-Paper-Conference.pdf

- Grade: A- (peer-reviewed measurement)
- Bucket: attention. The sparse-prefill frontier advanced: most keys are irrelevant to most queries — selecting the right 12 percent preserves accuracy. Prefill compute is largely wasted attention work. The ttft reduction mechanism complements caching: cache for repeated prefixes, sparsity for novel ones.
