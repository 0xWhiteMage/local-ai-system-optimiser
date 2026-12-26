# Wave: entry 3407 (2026-12-26)

## 3407. in independent measurement tpp typically underperforms default linux due to erroneous page migration decisions and resulting excessive overhead — measurement — https://arxiv.org/abs/2409.14317

- Grade: A- (peer-reviewed measurement)
- Bucket: linux-memory. The tiering replication failure documented: the production-validated mechanism loses to the default when working sets exceed fast-tier capacity or migration decisions misfire — exactly the workload-dependent shape. Tiered memory performance is migration-decision quality dependent. No universal placement policy exists even with vendor backing.
