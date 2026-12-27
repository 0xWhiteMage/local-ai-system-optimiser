# Wave: entry 9626 (2026-12-26)

## 9626. RL-systems measurement: weight synchronisation from trainer to rollout workers is highly inefficient in existing designs — transfers move bytes the reader does not need, weights that did not change since the last update, and offloaded bytes unnecessarily; treating synchronisation as a weight-sharing problem through a pooled copy lets each worker read only its own shard or only changed elements. Post-training infrastructure cost is partly an artefact of transfer-based design rather than inherent to the update rate, so cluster sizing based on observed transfer loads overstates requirements. https://arxiv.org/abs/2612.18092

- Grade: B+
- Bucket: measurement-validity
