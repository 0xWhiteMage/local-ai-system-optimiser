# Wave: entry 2320 (2026-12-25)

## 2320. oom killer picks the largest rss process not the cause: child that caused the shortage survives while innocent parent dies — mechanism documentation — https://hftlie.com/ch32/
- Grade: A- (mechanism documentation)
- Bucket: memory-management. The oom victim-selection critique mechanized: badness is essentially size — the kernel cannot know causation. Inference hosts running the largest processes are structurally the most likely victims of any memory shortage, even caused by others. oom_score_adj tuning protects specific processes but the fundamental inversion is architectural. Relevant to protecting inference servers from being sacrificed for batch-job memory growth.
