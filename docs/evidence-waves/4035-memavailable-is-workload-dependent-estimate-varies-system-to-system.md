# Wave: entry 4035 (2026-12-26)

## 4035. memavailable is explicitly an estimate whose accuracy varies from system to system per kernel documentation: the most-used capacity metric is workload-dependent — vendor documentation — https://man7.org/linux/man-pages/man5/proc_meminfo.5.html

- Grade: A+ (kernel documentation)
- Bucket: measurement. The memavailable caveat documented: the standard capacity metric embeds assumptions about reclaimability that vary with system state making capacity arithmetic unreliable under unusual memory conditions — free memory is an estimate not a measurement. Capacity observability is heuristic. Memory availability is modeled not measured.
