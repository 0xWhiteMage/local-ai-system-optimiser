# Wave: entry 1324 (2026-12-24)

## 1324. continuous batching worth 8x throughput over static; pagedattention adds another 2.7-8x over orca — serving-systems measurements — https://www.anyscale.com/blog/continuous-batching-llm-inference
- Grade: B+ (industry measurements corroborating peer-reviewed OSDI/SOSP results)
- Bucket: serving. The serving-throughput multiplier chain quantified: iteration-level scheduling yields ~8x over static batching, memory-management quality (PagedAttention vs Orca) adds another 2.7-8x, and naive systems leave up to 22-23x on the table. Serving throughput is dominated by scheduling and memory-management software, not hardware — corroborating the 15.7x engine-dominated finding from another direction.
