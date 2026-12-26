# Wave: entry 3891 (2026-12-26)

## 3891. batching fails to help expert-streaming decode: aggregate throughput peaks at batch 8 then collapses at batch 32 because expert union saturates the whole model — measurement — https://arxiv.org/abs/2608.18261

- Grade: B+ (controlled measurement)
- Bucket: serving. A batching negative result pre-registered: the union-of-experts model predicts throughput should rise with batch but measurement shows collapse past 8 streams — when every expert is needed there is no reuse economy left. Batching benefits are workload-locality-dependent. Concurrent streams can interfere destructively.
