# Wave: entry 4744 (2026-12-26)

## 4744. file page reclaim is roughly an order of magnitude faster than anonymous reclaim because most file pages are clean while anonymous pages require compression making file-cache loss the hidden cost of anon-heavy reclaim — production analysis — https://doi.org/10.1145/3828523.3857058

- Grade: A (production fleet analysis)
- Bucket: linux-memory. The reclaim speed asymmetry exact: clean file pages reclaim 10x faster than compressible anon making policies that sacrifice file cache pay hidden refault latency — 10x cost asymmetry. compression-taxed. reclaim composition matters.
