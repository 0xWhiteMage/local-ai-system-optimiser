# Wave: entry 9238 (2026-12-26)

## 9238. Offline batch inference: the growing KV cache shrinks the runnable batch, pushing it below the hardware ridge point and leaving decode memory-bound — arithmetic intensity degrades within a single batch run as generation proceeds; load imbalance from long-tail output lengths is unavoidable for static schedules because generation lengths are unpredictable. https://arxiv.org/abs/2612.05145

- Grade: A-
- Bucket: memory-hierarchy
