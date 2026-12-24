# Wave: entry 1474 (2026-12-24)

## 1474. swap io rate not swap size predicts stalls: the compressed-memory-to-swap transition is the cliff edge — macos measurement — https://searoom.app/blog/swap-io-vs-swap-size/
- Grade: B (single-machine documented measurement)
- Bucket: memory-pressure. The swap-stall distinction measured: swap SIZE is nearly irrelevant to performance but swap I/O RATE is the stall predictor — static swap usage is harmless while active swapping is the collapse signature. Memory-pressure monitoring should track swap-in/out rates not occupancy: corroborates the watchdog's rate-based rather than threshold-based design.
