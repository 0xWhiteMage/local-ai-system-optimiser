# Wave: entry 4391 (2026-12-26)

## 4391. l3 bandwidth does not scale linearly across a ccx with four cores achieving only 151 gbsec versus single-core 46 gbsec: shared cache bandwidth is contended well before dram — measurement — https://research.spec.org/icpe_proceedings/2022/proceedings/p165.pdf

- Grade: B+ (controlled measurement)
- Bucket: linux-memory. The cache contention documented: l3 bandwidth per core drops 60 percent from one to four cores making cache sharing a bandwidth tax before memory — cache is contended. Scaling is sublinear. Sharing costs bandwidth.
