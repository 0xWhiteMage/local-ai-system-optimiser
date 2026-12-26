# Wave: entry 4824 (2026-12-26)

## 4824. orca allows hybrid batches mixing prefill and decode while vllm restricts batches to single phase making batch composition a fundamental scheduler design fork with different stability properties — analysis — https://arxiv.org/html/2504.07347v1

- Grade: B+ (controlled measurement, analytical)
- Bucket: serving. The batch composition fork: mixing phases in one batch versus separating them is the core scheduler design decision determining both throughput and stability — design fork. composition matters. engine-owned.
