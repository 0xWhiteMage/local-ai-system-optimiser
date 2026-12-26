# Wave: entry 3189 (2026-12-26)

## 3189. the optimal tensor and pipeline parallelism combination is both llm-specific and intent-specific: latency memory and cost are each minimized by different configurations — measurement — https://dl.acm.org/doi/full/10.1145/3712285.3759867

- Grade: A (peer-reviewed measurement)
- Bucket: tensor-parallel. The parallelism-configuration fragmentation quantified: even within one gpu type, the right parallelism depends on which model and which objective — no configuration dominates across even two objectives. Deployment configuration is a per-model-per-intent decision, replicating no-universal-answer at the parallelism layer with cost added as a third dimension.
