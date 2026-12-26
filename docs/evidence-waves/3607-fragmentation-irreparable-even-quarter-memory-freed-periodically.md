# Wave: entry 3607 (2026-12-26)

## 3607. memory pressure causes fragmentation to irreparably worsen by up to an order of magnitude even when a quarter of memory is periodically freed: freed pages are quickly claimed by file cache preventing merging — measurement — https://arxiv.org/abs/2401.03523

- Grade: A- (peer-reviewed measurement)
- Bucket: linux-memory. The fragmentation irreversibility documented across 248 machines: reclamation breaks homogeneous regions and the freed memory gets reabsorbed before contiguity can recover — the damage is permanent once pressure occurs. Prevention through headroom is the only strategy since cure is impossible. Validates proactive memory headroom over reactive reclamation.
