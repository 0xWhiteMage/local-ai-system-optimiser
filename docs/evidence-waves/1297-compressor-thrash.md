# Wave: entry 1297 (2026-12-24)

## 1297. removing application-level caching yields 38 percent speedup by eliminating macos memory compressor thrashing — flash-moe measured inversion — https://raw.githubusercontent.com/danveloper/flash-moe/main/paper/flash_moe.pdf
- Grade: B+ (controlled end-to-end measurement of a counterintuitive configuration inversion)
- Bucket: apple-memory. Production-scale Apple memory evidence: streaming a 397B model on a 48GB Mac at 5.74 tok/s required REMOVING all application-level caching and letting the macOS page cache manage expert data exclusively — yielding 38% speedup by eliminating memory-compressor thrashing. Application caches that duplicate page-cache contents force the compressor to churn: on memory-constrained Apple inference, less caching is more performance.
