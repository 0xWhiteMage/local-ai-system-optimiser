# Wave: entry 4444 (2026-12-26)

## 4444. zswap achieves 3x compression ratio 67 percent memory savings at median with 6.4 microsecond decompression latency but 31 percent of cold memory is incompressible — production measurement — https://dl.acm.org/doi/pdf/10.1145/3297858.3304053

- Grade: A (production fleet measurement, Google ASPLOS)
- Bucket: linux-memory. The zswap production profile documented: compression saves two-thirds of memory at microsecond cost but a third of cold memory resists compression making savings content-dependent — zswap saves 67 percent. Content determines. Incompressible fraction large.
