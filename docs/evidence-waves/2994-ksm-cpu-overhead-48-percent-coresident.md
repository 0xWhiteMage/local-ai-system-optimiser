# Wave: entry 2994 (2026-12-26)

## 2994. ksm consumes average 48 percent cpu when co-running with applications: memory deduplication is a compute tax on the host — hyperscale measurement — https://www.usenix.org/system/files/atc25-ji.pdf

- Grade: A (peer-reviewed production measurement)
- Bucket: linux-memory. The deduplication tax quantified at hyperscale: ksm scanning burns half a machine's cpu to save memory — the trade is compute for capacity, viable only when memory is the binding constraint and cpu is free. On inference hosts where both matter, ksm is usually wrong. Memory-saving mechanisms have cpu price tags invisible in memory accounting.
