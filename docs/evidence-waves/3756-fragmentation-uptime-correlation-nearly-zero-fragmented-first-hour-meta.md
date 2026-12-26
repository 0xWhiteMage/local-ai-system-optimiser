# Wave: entry 3756 (2026-12-26)

## 3756. memory fragmentation shows near-zero correlation with server uptime pearson 0.00286 because servers fragment within the first hour: reboots do not prevent fragmentation — measurement — http://www.cs.cmu.edu/~dskarlat/publications/contiguitas_isca23.pdf

- Grade: A+ (production fleet measurement)
- Bucket: linux-memory. The fragmentation-uptime myth retired at fleet scale: 23 percent of meta servers cannot allocate a single 2mb hugepage and 59 percent cannot allocate 32mb regardless of uptime — fragmentation is workload-driven not age-driven. Rebooting provides no sustained benefit. Dynamic 1gb allocation is practically impossible in production.
