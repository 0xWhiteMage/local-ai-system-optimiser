# Wave: entry 3582 (2026-12-26)

## 3582. direct reclaim costs 7 microseconds per reclaimed page versus 3.5 for idle background reclaim while reclamation on huge-memory systems scans billions of pages potentially offsetting the memory it recovers — measurement — https://pages.cs.wisc.edu/~markm/papers/dissertation.pdf

- Grade: A (peer-reviewed dissertation measurement)
- Bucket: linux-memory. The reclaim cost structure quantified per page: direct reclaim is doubly expensive per page and blocks the allocating thread — the worst cost arrives exactly when the system can least afford it. Scanning costs scale with total memory so bigger machines pay more for the same pressure. Validates watermark headroom keeping allocations out of direct reclaim.
