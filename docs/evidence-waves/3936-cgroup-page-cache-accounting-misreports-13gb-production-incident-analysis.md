# Wave: entry 3936 (2026-12-26)

## 3936. production incident analysis shows cgroup page cache accounting misreporting 31gb versus 44gb actual: memory accounting errors hide real consumption until hosts die — measurement — https://nllqi2fkfy-prod.usenix.org/system/files/srecon21_slides_ahammed.pdf

- Grade: A- (production incident analysis)
- Bucket: linux-memory. The cgroup accounting unreliability documented in production: shared page cache attribution produces numbers that diverge from physical reality by tens of gigabytes — capacity decisions made on cgroup statistics can be wrong by design. Memory accounting is approximate where sharing exists. Observability infrastructure miscounts shared memory.
