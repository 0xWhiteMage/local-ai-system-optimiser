# Wave: entry 3096 (2026-12-26)

## 3096. zram reduces workload runtime 76-87 percent versus ssd swap under memory pressure with psi full stall time down 53-82 percent: compression beats device io decisively in constrained memory — controlled measurement — https://doi.org/10.60032/jiit.2026.4.3.87

- Grade: B+ (controlled measurement)
- Bucket: linux-memory. The compression-versus-device economics measured directly: compute is cheaper than io even on modern nvme — memory compression is bandwidth multiplication, not just capacity expansion. Validates zram as the correct first tier under memory pressure. The psi measurements tie the improvement to the kernel thrashing metric the doctor detection already watches.
