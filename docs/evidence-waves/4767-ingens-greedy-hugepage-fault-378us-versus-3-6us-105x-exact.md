# Wave: entry 4767 (2026-12-26)

## 4767. greedy hugepage allocation raises page fault latency from 3.6 to 378 microseconds even unfragmented because zeroing 2mb costs 512x a base page making promotion synchronous cost inherent — measurement — https://usenix.org/system/files/conference/osdi16/osdi16-kwon.pdf

- Grade: A (peer-reviewed measurement, OSDI)
- Bucket: linux-memory. The synchronous promotion tax exact: hugepage faults cost 105x base faults before fragmentation because zeroing scales with page size making eager promotion inherently latency-harmful — 105x slower. zeroing-inherent. osdi-measured.
