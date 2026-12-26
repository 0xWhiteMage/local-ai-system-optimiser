# Wave: entry 3615 (2026-12-26)

## 3615. compressed-memory offloading saves 7-12 percent but fails for quantized byte-encoded data compressing only 1.3-1.4x where ssd offload achieves 10-19 percent: the correct backend is workload-data-dependent — measurement — https://cacm.acm.org/research-highlights/tmo-transparent-memory-offloading-in-datacenters/

- Grade: A+ (production fleet measurement)
- Bucket: linux-memory. The offload-backend tradeoff quantified at fleet scale: compression versus ssd is not a hierarchy but a workload-dependent choice — ml models with pre-quantized weights gain nothing from compression because already compressed. Validates zram ineffectiveness for compressed gguf. Backend selection requires knowing the data compressibility.
