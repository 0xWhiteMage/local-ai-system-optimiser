# Wave: entry 3678 (2026-12-26)

## 3678. advanced cache eviction algorithms fail to outperform simple lru for llm prefix reuse while belady oracle sits far above all online algorithms: the headroom is real but unreachable online — measurement — https://arxiv.org/html/2609.28870v3

- Grade: B+ (controlled measurement)
- Bucket: kv-cache. The eviction sophistication ceiling documented: prefix reuse patterns defeat algorithmic cleverness because reuse depends on future request arrivals which are unpredictable — the gap to oracle is information-theoretic not algorithmic. Simple policies are optimal given available information. Another no-free-lunch result.
