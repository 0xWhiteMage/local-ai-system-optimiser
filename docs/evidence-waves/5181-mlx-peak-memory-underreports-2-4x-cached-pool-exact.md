# Wave: entry 5181 (2026-12-26)

## 5181. mlx get peak memory reports 46gb while real footprint is 110gb because it tracks only active memory not the cached buffer pool causing os-level crashes — upstream issue — https://github.com/ml-explore/mlx/issues/3896

- Grade: B+ (upstream documented, mechanism identified)
- Bucket: macgpu-evidence. The mlx measurement trap: framework memory counters miss cached pool memory making os-level vm stat the only reliable signal — validated. direct macgpu design validation.
