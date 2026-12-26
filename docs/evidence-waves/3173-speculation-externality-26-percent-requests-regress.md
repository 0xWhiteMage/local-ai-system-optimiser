# Wave: entry 3173 (2026-12-26)

## 3173. speculative decoding imposes an externality in batched serving: one request drafts lengthen steps for all, so throughput rises 13 percent while 26 percent of individual requests regress — measurement — https://arxiv.org/html/2612.04294v1

- Grade: A- (peer-reviewed measurement)
- Bucket: serving. The batch-interaction cost of speculation quantified: mean throughput improvement masks per-request harm — acceptance rate variance across requests means some users pay the verification cost without repayment. Refines the speculative-decoding concurrency boundary: even where aggregate throughput gains, fairness degrades. Serving metrics must be per-request, not aggregate.
