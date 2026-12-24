# Wave: entry 1669 (2026-12-24)

## 1669. core kernel operations have gotten slower over time: select 100 percent slower in two years, eleven changes account for most slowdowns, and disabling them speeds redis up to 56 percent — kernel evolution analysis — https://doi.org/10.1145/3341301.3359640
- Grade: A (peer-reviewed longitudinal study)
- Bucket: kernel-evolution. Kernel performance is not monotonic improvement: security enhancements and features steadily tax core operations, with some operations doubling in cost. Crucially, 8 of 11 slowdown changes are avoidable by kernel reconfiguration — meaning kernel CONFIGURATION is a first-order performance variable worth double-digit application percentages. Counterbalances the ledger's kernel-version-improvement findings: which direction the kernel moves depends on which subsystems your workload exercises.
