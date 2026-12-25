# Wave: entry 1778 (2026-12-25)

## 1778. benchmark harnesses silently underdeliver requested load: harness asked for 200 qps delivered 38 due to python gil in single-process loadgen; client-induced delay up to 58 seconds made healthy server appear bottlenecked — google measurement analysis — https://ai.engineer/talks/l1-D89bAuOA-are-llm-performance-benchmarks-reliable
- Grade: A- (measurement-system analysis by major operator)
- Bucket: measurement-methodology. The client is part of the experiment: single-process Python harnesses cap at one cpu regardless of machine size, and the shortfall is SILENT — results print without warning that the server received a third of the requested load. Comparing harness outputs across machines compares different experiments. Streaming token collection itself can overwhelm the client. Validate the harness against a zero-latency simulated server before trusting any server measurement.
