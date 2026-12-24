# Wave: entry 1287 (2026-12-24)

## 1287. kv cache memory waste quantified: pre-paged serving systems use only 20.4-38.2 percent of memory for actual token states — pagedattention — https://arxiv.org/abs/2309.06180
- Grade: A (peer-reviewed, canonical measurement)
- Bucket: memory-efficiency. The fragmentation taxonomy with numbers: pre-PagedAttention serving systems waste 60-80% of KV memory — Orca-Max uses only 20.4% for actual token states with 57.3% lost to internal fragmentation — while paged allocation reaches 96.3% utilization. Memory efficiency in serving is dominated by allocation architecture, not capacity: the same GPU serves 3-5x more tokens when allocation stops wasting.
