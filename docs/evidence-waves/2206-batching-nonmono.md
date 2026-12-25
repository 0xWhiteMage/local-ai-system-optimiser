# Wave: entry 2206 (2026-12-25)

## 2206. output length distribution determines whether batching helps or hurts queueing: heavy-tailed outputs make large batches worse — optimal batch size exists and is load-dependent — queueing analysis — https://arxiv.org/html/2407.05347v2
- Grade: A- (queueing-theoretic analysis with simulation)
- Bucket: serving-config. The batching-queueing interaction formalized: batching is not monotonically good — with variable output lengths, long outputs strand short ones in the batch. At low arrival rates waiting for batch-fill adds delay; at high rates large batches inflate maximum output size. Yet another dimension where the optimum is a function of the operating point, computable only with workload knowledge.
