# Wave: entry 4814 (2026-12-26)

## 4814. overlapping context streaming with prefill reduces time-to-first-token because ingestion and computation pipeline instead of serialize making input delivery part of the critical path — measurement — https://rajveerbachkaniwala.com/assets/stream2llm-mlsys26.pdf

- Grade: B+ (controlled measurement)
- Bucket: serving. The ingestion overlap win: streaming input during prefill pipelines the two serial phases making client-side delivery rate a ttft variable — pipeline overlap. ingestion matters. protocol-level.
