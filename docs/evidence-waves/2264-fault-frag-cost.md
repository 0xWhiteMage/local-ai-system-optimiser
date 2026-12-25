# Wave: entry 2264 (2026-12-25)

## 2264. fragmented systems have significantly worse page-fault latency across all workloads: zeroing and allocation dominate — cbmm measurement — https://nllqi2fkfy-prod.usenix.org/system/files/atc22-mansi.pdf
- Grade: A (peer-reviewed)
- Bucket: memory-management. The fragmentation cost on the fault path measured directly: aged systems fault slower — allocation has to search harder. Replicates the fragmentation-evidence line with fault-level instrumentation. System age is a performance variable independent of workload — long-running inference hosts degrade structurally.
