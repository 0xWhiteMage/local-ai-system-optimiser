# Wave: entry 4686 (2026-12-26)

## 4686. first-touch numa placement nearly doubles runtime versus interleaving for shared-memory workloads because initializing threads centralize shared pages on one node making default placement worst-case for multi-worker sharing — measurement — https://cacm.acm.org/practice/challenges-of-memory-management-on-modern-n-uma-systems/

- Grade: B+ (controlled measurement, CACM)
- Bucket: linux-memory. The first-touch trap: default numa placement centralizes shared pages because initialization threads run first making shared-memory workloads worst-case by default — 2x slowdown. initialization-order. interleave safer.
