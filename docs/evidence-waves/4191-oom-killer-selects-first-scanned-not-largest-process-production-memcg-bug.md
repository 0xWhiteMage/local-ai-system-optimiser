# Wave: entry 4191 (2026-12-26)

## 4191. production memcg oom killer selects the first scanned process not the largest memory consumer when all processes share oom_score_adj: victim selection is scan-order-determined not memory-determined — measurement — https://github.com/apritzel/linux/commit/9066e5cfb73cdbcdbb49e87999482ab615e9fc76

- Grade: A (upstream kernel commit)
- Bucket: linux-memory. The oom selection flaw confirmed upstream: victim selection is scan-order not memory-size making oom kills arbitrary within containers — the oom killer is not memory-aware. Scan order determines death. Size is irrelevant.
