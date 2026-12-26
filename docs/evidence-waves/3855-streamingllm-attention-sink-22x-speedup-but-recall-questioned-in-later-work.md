# Wave: entry 3855 (2026-12-26)

## 3855. attention sinks enable infinite-length streaming with 22x speedup but subsequent work shows recall at 8x window is only 25 percent identical to plain eviction: fluency is preserved while memory is lost — measurement — https://proceedings.iclr.cc/paper_files/paper/2024/file/5e5fd18f863cbe6d8ae392a93fd271c9-Paper-Conference.pdf

- Grade: A (iclr plus replication)
- Bucket: kv-cache. The attention-sink paradox: keeping initial tokens stabilizes generation without preserving information — perplexity benchmarks overstate eviction quality because they test fluency not recall. Streaming techniques trade memory for the appearance of continuity. Cache eviction consequences are invisible in standard metrics.
