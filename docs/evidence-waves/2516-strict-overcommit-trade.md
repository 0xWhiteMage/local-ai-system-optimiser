# Wave: entry 2516 (2026-12-25)

## 2516. strict overcommit converts oom kills into clean allocation failures: only the offending query fails versus whole backend killed with all client connections — production measurement — https://clickhouse.com/blog/lessons-from-strict-overcommit-on-postgres
- Grade: A- (production measurement, clickhouse cloud)
- Bucket: memory-management. The overcommit-mode decision quantified in production: failure containment versus availability tradeoff — strict mode fails allocations cleanly but can refuse memory while ram is free; default mode permits everything then kills unpredictably. Which failure mode you prefer is workload-dependent: databases prefer clean failure. No universal overcommit answer — validates the memory-policy advisory posture.
