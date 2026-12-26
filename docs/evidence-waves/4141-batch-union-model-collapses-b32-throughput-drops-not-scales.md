# Wave: entry 4141 (2026-12-26)

## 4141. batch throughput should scale as expert union approaches whole model but collapses at batch 32: concurrent streams contend for storage bandwidth making batching harmful for streamed inference — measurement — https://arxiv.org/abs/2608.18261

- Grade: A- (pre-registered measurement study)
- Bucket: serving. The batch streaming inversion documented: batching helps amortize weight reads in theory but storage contention inverts the benefit at scale making concurrent streamed inference self-defeating — batching streamed models backfires. Concurrency contends. Storage sharing is not free.
