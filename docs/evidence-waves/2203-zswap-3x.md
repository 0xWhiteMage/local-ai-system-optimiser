# Wave: entry 2203 (2026-12-25)

## 2203. zswap achieves 3x median compression at warehouse scale but 31 percent of cold memory is incompressible: decompression 6.4 microseconds median — application-dependent 2-6x — google fleet measurement — https://dl.acm.org/doi/pdf/10.1145/3297858.3304053
- Grade: A (warehouse-scale fleet measurement)
- Bucket: memory-management. The compression economics at scale: memory savings are real but bounded by content — a third of cold memory doesn't compress at all. Inference weight data sits at the incompressible end (quantized high-entropy). The compression-capacity strategy works for typical datacenter memory but the benefit is content-determined — measured compression ratios on your own data or it didn't happen.
