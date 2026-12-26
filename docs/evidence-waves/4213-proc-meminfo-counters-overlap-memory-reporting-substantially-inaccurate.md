# Wave: entry 4213 (2026-12-26)

## 4213. proc meminfo counters overlap and may not add up to overall memory usage with substantial differences for some workloads: linux memory reporting is systematically unreliable — measurement — https://www.kernel.org/doc/html/latest/filesystems/proc.html

- Grade: A (kernel documentation)
- Bucket: linux-memory. The memory accounting unreliability documented: overlapping counters mean reported memory categories cannot be summed accurately making memory analysis based on meminfo systematically misleading — memory reporting is approximate. Categories overlap. Totals dont add up.
