# Wave: entry 2823 (2026-12-26)

## 2823. pre-pagedattention serving systems used only 20.4-38.2 percent of kv cache memory for actual tokens: reserved slots internal fragmentation and external fragmentation are pure waste — the foundational quantification — https://arxiv.org/html/2309.06180

- Grade: A (peer-reviewed, foundational)
- Bucket: kv-cache. The original sin of kv memory management quantified: contiguous pre-allocation wasted up to 80 percent of cache memory — paged allocation exists because the waste was measured, not theorized. The fragmentation taxonomy transfers directly to host memory management: reservation is not use, internal fragmentation is invisible until completion, external fragmentation is never usable. Memory efficiency is an allocation-granularity question.
