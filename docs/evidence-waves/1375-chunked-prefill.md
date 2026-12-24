# Wave: entry 1375 (2026-12-24)

## 1375. chunked prefill eliminates decode stalls: ttft improves 3.5x at p95 and 16.8x median on 8k prompts — controlled serving measurement — https://arxiv.org/abs/2611.05991
- Grade: A- (controlled experimental evaluation)
- Bucket: serving. Chunked-prefill's benefit measured in controlled isolation: splitting prefills into decode-sized chunks lets hybrid batches piggyback prefill compute on decode slack — TTFT improves 3.5x at P95 and up to 16.8x for long prompts with zero throughput cost. The decode-stall problem is a scheduling artifact, not a hardware limit: prefill granularity is the lever.
