# Wave: entry 3540 (2026-12-26)

## 3540. proactive kv swapping outperforms recompute-based preemption by 2.7x under memory pressure: the choice between discarding and moving cache state is a 2.7x serving variable — measurement — https://nllqi2fkfy-prod.usenix.org/system/files/conference/nsdi26/nsdi26spring_wu-bingyang_prepub.pdf

- Grade: A- (peer-reviewed measurement)
- Bucket: serving. The preemption-strategy economics quantified: recomputation pays full prefill cost again while swap-out pays only pcie transfer — memory movement is cheaper than compute repetition for kv state. The preemption cliff is partly avoidable through transfer-based eviction. Engine-level but defines what memory pressure costs serving.
