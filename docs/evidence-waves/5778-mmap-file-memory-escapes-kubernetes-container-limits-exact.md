# Wave: entry 5778 (2026-12-26)

## 5778. mmap backed file memory escapes kubernetes container memory limits allowing unbounded rss file allocation that triggers node level oom kills of innocent victims making container memory containment incomplete by design — production issue documented — https://github.com/kubernetes/kubernetes/issues/116895

- Grade: B+ (production issue documented)
- Bucket: memory-evidence. Container memory containment hole replication: mmap file memory bypasses limits adding to the cgroup accounting failure evidence class — production documented.
