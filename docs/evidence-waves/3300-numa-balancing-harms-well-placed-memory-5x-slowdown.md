# Wave: entry 3300 (2026-12-26)

## 3300. numa balancing migrates over 60 percent of memory even when placement is already correct: minife runs 2.89-5.66x faster with balancing entirely disabled — measurement — https://arxiv.org/abs/2612.28865

- Grade: A- (peer-reviewed measurement)
- Bucket: linux-memory. The strongest numa-balancing negative yet: the mechanism cannot distinguish well-placed from misplaced memory reliably enough — it imposes scan faults and migration churn on applications that were never wrong. Single-application machines should not balance: the machinery exists for multi-tenant placement correction and taxes everything else. Validates the numa read-only posture definitively.
