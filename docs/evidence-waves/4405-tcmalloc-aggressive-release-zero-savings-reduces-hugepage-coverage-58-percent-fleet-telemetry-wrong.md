# Wave: entry 4405 (2026-12-26)

## 4405. tcmalloc aggressive memory release produces zero actual memory savings while reducing hugepage coverage to 58 percent fleetwide because telemetry misreads fragmentation — measurement — https://doi.org/10.1145/3459898.3463905

- Grade: A (production fleet measurement, Google)
- Bucket: linux-memory. The telemetry trap documented: allocator telemetry suggesting fragmentation drives release tuning that costs coverage without saving memory — telemetry misleads. Release is free. Savings are illusory.
