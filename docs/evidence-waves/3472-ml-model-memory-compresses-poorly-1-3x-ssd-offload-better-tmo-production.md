# Wave: entry 3472 (2026-12-26)

## 3472. ml model memory using quantized byte-encoded values compresses only 1.3-1.4x making compressed-memory offloading ineffective for inference payloads: meta production routes them to ssd offload instead — measurement — https://dl.acm.org/doi/10.1145/3746651

- Grade: A (Meta production measurement, fleet-wide)
- Bucket: linux-memory. The compressed-memory inference blind spot confirmed at production scale: gguf-style quantized weight memory is already near-entropy-dense so zswap-class mechanisms cannot shrink it — compression benefits belong to compressible workloads. Replicates the zram incompressible-data trap with fleet numbers. Memory savings for inference come from capacity tiering not compression.
