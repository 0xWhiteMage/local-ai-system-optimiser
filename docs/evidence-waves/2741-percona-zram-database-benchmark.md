# Wave: entry 2741 (2026-12-26)

## 2741. percona zram versus zswap database benchmark: measured under database workloads with ai-agent-written writeup explicitly disclosed — measurement compilation — https://github.com/Percona-Lab/zram-zswap-db-benchmark

- Grade: C+ (measured data, transparently disclosed methodology caveats)
- Bucket: measurement-methodology. Notable for the disclosure practice: the write-up openly states an ai agent ran and wrote the study under human direction with spot-checking only — the new honesty frontier for measurement literature. Database-specific compressed-swap evidence: database buffer pools interact with compressed swap differently than anonymous application memory because the pool is itself a cache — double-buffering risk makes the database case its own operating point.
