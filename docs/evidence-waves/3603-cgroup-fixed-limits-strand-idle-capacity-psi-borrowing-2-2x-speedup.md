# Wave: entry 3603 (2026-12-26)

## 3603. fixed cgroup memory limits strand capacity in idle tenants while active tenants suffer pressure: psi-guided borrowing of idle headroom yields up to 2.2x aggregate speedup with fairness above 0.91 — measurement — https://cis.temple.edu/~jiewu/research/publications/Publication_files/Architecture%20I%20-%20AEQUAMEM%EF%BC%9A%20Why%20Reclaim%20at%20Local%20Limits%20When%20You%20Can%20Borrow%20Idle%20Capacity%20from%20Other%20Tenants%EF%BC%9F.pdf

- Grade: B+ (controlled measurement)
- Bucket: linux-memory. The static-isolation cost quantified: memory limits create artificial scarcity amid actual abundance — utilization and isolation are in direct tension under static allocation. Psi enables dynamic rebalancing that preserves fairness while recovering stranded capacity. The cgroup abstraction assumes static demand that production workloads never have.
