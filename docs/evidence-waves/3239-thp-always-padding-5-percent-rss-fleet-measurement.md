# Wave: entry 3239 (2026-12-26)

## 3239. java fleet measurement: switching from thp always to madvise dropped resident memory 5 percent across the fleet — 3 gib per container at p99 — because always pads every mapping to 2mb — measurement — https://www.azul.com/blog/how-one-large-java-fleet-enabled-transparent-huge-pages-without-the-memory-bloat/

- Grade: B+ (production fleet measurement)
- Bucket: linux-memory. The thp memory tax measured in production: the padding cost is real continuous and invisible per-process — one byte touched charges a full 2mb page. Memory footprint comparisons across thp modes are systematically confounded. Validates madvise as the correct default shape: the beneficiary opts in, everyone else avoids the tax.
