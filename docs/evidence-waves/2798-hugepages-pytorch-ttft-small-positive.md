# Wave: entry 2798 (2026-12-26)

## 2798. hugepages with pytorch decrease ttft 1-6 percent and increase throughput same range: benefits concentrate in storage load — measurement — https://cdn.sessionize.com/download/mgacwez~UzjUWCtEtU7LHxAwstiLeG.pdf~python-conf-na-2026-poster-using-hugepages-with-pytorch-for-faster-llm-inference.pdf

- Grade: B- (conference measurement)
- Bucket: cpu-inference. Independent replication of the small-positive hugepage result: single-digit percentage improvements, real but not transformative. The hugepage benefit class is confirmed as modest-positive for inference — consistent with the upstream llama.cpp adoption being opt-in rather than default. Small certain gains with bounded downside are exactly what opt-in experimental tiers are for.
