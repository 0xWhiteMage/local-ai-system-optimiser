# Wave: entry 4834 (2026-12-26)

## 4834. ssd read and write p99 latency varies from 470 microseconds to 9.3 milliseconds across meta fleet device generations making offload backend performance device-specific by 20x — production measurement — https://doi.org/10.1145/3746651

- Grade: A+ (production fleet measurement, Meta)
- Bucket: linux-memory. The backend heterogeneity: nominally equivalent datacenter ssds differ 20x in latency making swap backend performance a hardware lottery — 20x spread. device-specific. fleet-wide truth.
