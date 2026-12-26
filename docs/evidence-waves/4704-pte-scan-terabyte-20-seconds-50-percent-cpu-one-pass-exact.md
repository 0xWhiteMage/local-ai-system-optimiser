# Wave: entry 4704 (2026-12-26)

## 4704. linear pte scanning of a 1tb memory footprint takes over 20 seconds even at 50 percent cpu utilization making scan-based memory telemetry fundamentally non-scaling at terabyte memory sizes — measurement — https://www.usenix.org/publications/loginonline/telescope-profiling-memory-access-patterns-terabyte-scale

- Grade: A- (controlled measurement, USENIX)
- Bucket: linux-memory. The scan scaling wall exact: page-table scanning cost grows linearly with memory making aging-based management impractical at modern capacities without hardware assistance — 20s per scan at 1tb. non-scaling. hardware needed.
