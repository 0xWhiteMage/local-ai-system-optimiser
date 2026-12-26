# Wave: entry 2911 (2026-12-26)

## 2911. incompressible data is the zram trap: stores pages at full size 1.56gb ram for 1.58gb data while zswap rejects them to disk but becomes slower than plain swap — compressibility determines which mechanism wins — measured comparison — https://www.bigiron.cc/guides/zswap-vs-zram-measured-under-memory-pressure

- Grade: B+ (controlled measurement)
- Bucket: zram-zswap. The compressibility boundary quantified: compressed swap only helps compressible memory — media, encrypted data, and already-compressed caches defeat it completely. Model weights in compressed gguf formats are partially incompressible: zram backing for inference hosts stores some pages at full cost. Mechanism selection requires knowing your memory's compressibility distribution, which almost nobody measures.
