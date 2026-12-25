# Wave: entry 2454 (2026-12-25)

## 2454. a single unmovable page pollutes an entire 2mb pageblock: 0.19 percent misplaced pages can fragment all memory worst case — fragmentation mechanism — asplos peer-reviewed — https://apanwariisc.github.io/publications/asplos-2018-illuminator/illuminator-asplos18.pdf
- Grade: A (asplos peer-reviewed)
- Bucket: memory-management. The fragmentation asymmetry mechanized: destruction is cheap, repair expensive — a handful of kernel allocations in the wrong place permanently fragment gigabytes. Explains why fragmentation appears within the first hour and never heals: the pollution mechanism is one-way.Compaction migrates optimistically and mostly fails (liu migration wastes cpu). Memory fragmentation is a ratchet by design, validating conservative allocation postures.
