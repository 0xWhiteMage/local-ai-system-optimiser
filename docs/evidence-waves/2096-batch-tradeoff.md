# Wave: entry 2096 (2026-12-25)

## 2096. decode tpot and throughput both increase with batch size: the tradeoff is intrinsic — the slo-feasible batch must be benchmarked per model per hardware — production measurement — https://arxiv.org/pdf/2603.04716v1
- Grade: A- (production measurement)
- Bucket: serving-config. The batch-size tradeoff quantified in its correct form: bigger batches buy throughput exactly by spending per-token latency — no configuration escapes the tradeoff. The feasible operating point depends on the slo, and the curves must be measured per deployment. Even within one engine on one machine, there is no configuration answer independent of service objectives.
