# Wave: entry 9900 (2026-12-26)

## 9900. FairBatching analysis of stall-free LLM-inference batching schedulers on realistic traces: Sarathi-style schedulers prevent decode stalls but introduce significant computational unfairness — they prioritize decode excessively, producing simultaneously underutilized decode slack AND unnecessary prefill queuing delays. The root cause is the non-monotonic nature of Time-Between-Tokens as a scheduling metric plus rigid decode prioritization that cannot adapt to workload bursts. Fair reclaiming of burst decode compute for prefill surges reduces TTFT tail latency up to 2.29x while maintaining TPOT SLOs, for 20 percent overall improvement. Decode-first scheduling is locally safe but globally wasteful: the same resources serve more requests when allocation follows burst structure rather than phase identity. Tail latency is a fairness artifact, not a capacity artifact — scheduling policy, not GPU count, determines much of the measured TTFT tail. https://arxiv.org/abs/2510.14392

- Grade: A-
- Bucket: measurement-validity
