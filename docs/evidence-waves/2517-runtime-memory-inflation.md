# Wave: entry 2517 (2026-12-25)

## 2517. ruby 3.3.8 maps 384mb virtual at startup: runtime bloat breaks strict memory budgets — allocation behavior is version dependent — production analysis — https://clickhouse.com/blog/lessons-from-strict-overcommit-on-postgres
- Grade: B+ (production analysis)
- Bucket: memory-management. Runtime memory behavior changes across versions unpredictably: virtual memory mappings balloon between releases, breaking commit accounting without using real memory. Application memory footprints are moving targets — capacity planning must remeasure across upgrades. Connects to the version-sensitivity evidence in a new dimension: virtual memory inflation.
