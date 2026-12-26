# Wave: entry 5541 (2026-12-26)

## 5541. interleaved numa memory allocation delivers approximately 30 percent performance uplift for memory bound cpu inference on amd epyc because distributing traffic across nodes beats locality for bandwidth bound workloads — engine maintainer measurement — https://github.com/vllm-project/vllm/pull/30800

- Grade: B+ (engine maintainer measurement)
- Bucket: numa-evidence. The interleaving replication in vllm: memory interleaving beats numa locality for inference by 30 percent confirming bandwidth distribution over access locality — engine measured. cross validation of the nps1 finding.
