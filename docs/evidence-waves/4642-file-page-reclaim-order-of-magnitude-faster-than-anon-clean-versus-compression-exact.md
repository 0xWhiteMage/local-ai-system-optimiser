# Wave: entry 4642 (2026-12-26)

## 4642. file page reclaim is roughly an order of magnitude faster than anonymous reclaim because most file pages are clean whereas anonymous pages require compression making file cache retention maintain the fast-reclaim pool — production measurement — https://doi.org/10.1145/3828523.3857058

- Grade: A (production measurement, Meta, SIGOPS)
- Bucket: linux-memory. The reclaim speed asymmetry exact: clean file pages reclaim 10x faster than compressible anonymous making file cache eviction the cheap path and anon reclaim inherently expensive — 10x faster. compression cost. file-first correct.
