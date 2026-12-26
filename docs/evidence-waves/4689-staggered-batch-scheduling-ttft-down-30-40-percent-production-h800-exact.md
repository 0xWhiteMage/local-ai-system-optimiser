# Wave: entry 4689 (2026-12-26)

## 4689. deliberately buffering requests to form optimal execution batches reduces ttft 30-40 percent and improves throughput 15-20 percent on production h800 clusters by eliminating internal queuing bubbles — production measurement — https://arxiv.org/html/2512.16134v1

- Grade: A- (production measurement, DeepSeek-V3 cluster)
- Bucket: serving. The dispatch timing effect: immediate dispatch creates pipeline bubbles so deliberate delay improves both latency and throughput simultaneously — counterintuitive strict win. production-validated. scheduling-owned.
