# Wave: entry 2927 (2026-12-26)

## 2927. chunked prefill trade measured exactly: 512-token chunks cut p99 tpot 40.6 percent while raising the median — running decodes share iterations with prefill work so each step slows — the trade is easy to state wrongly — production-trace measurement — https://spectrumofresearch.com/index.php/sr/article/download/58/58/119

- Grade: B+ (controlled measurement)
- Bucket: serving. The chunked-prefill arithmetic stated correctly: chunking does not speed anything up — it redistributes prefill cost across decode steps, trading median decode speed for tail smoothness. The chunked request itself gains nothing. Configuration advice that calls chunking an optimization is wrong: it is a latency-shape redistribution, correct only when tails matter more than medians.
