# Wave: entry 1127 (2026-12-24)

## 1127. ollama memory estimates ignore mmap: resident weights far below the estimate, eviction logic reads memavailable — bigiron analysis — https://www.bigiron.cc/guides/ollama-model-requires-more-system-memory-what-the-estimate-means
- Grade: B+ (controlled VM measurements with RSS verification)
- Bucket: memory-accounting. Ollama's memory estimate counts weights as anonymous memory, but mmap'd weights are page cache the kernel can drop under pressure: measured RSS 1701-1786 MiB against 2067-2476 MiB estimates. Eviction decisions use MemAvailable — validating the project's watchdog design choice independently.
