# Wave: entry 4619 (2026-12-26)

## 4619. pre-pagedattention serving systems used only 20.4-38.2 percent of kv cache memory for actual token states with the rest lost to reservation internal and external fragmentation making contiguous allocation structurally wasteful — measurement — https://arxiv.org/abs/2309.06180

- Grade: A (peer-reviewed measurement, SOSP)
- Bucket: serving. The memory waste baseline exact: contiguous kv allocation wastes 60-80 percent of memory making paged allocation a 3-5x effective capacity improvement — 20-38 percent useful. 60-80 wasted. Paging essential.
