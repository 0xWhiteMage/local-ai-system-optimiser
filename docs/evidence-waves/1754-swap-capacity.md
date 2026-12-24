# Wave: entry 1754 (2026-12-24)

## 1754. swap performance on constrained devices: nvme swap 10 percent faster than zram under memory pressure because compression advantage vanishes at capacity — raspberry pi ollama measurement — https://currtis1.github.io/AI/ollama/ollama-swapfile-testing/
- Grade: B- (single-operator controlled comparison)
- Bucket: memory-management. Even at small scale the pattern holds: zram and disk swap perform identically when the system is at capacity because the compression advantage is negated. And inference actively swaps during generation on memory-constrained devices — 423Mi swapped mid-inference for a 3B model. Memory pressure on inference machines is dynamic, not a load-time-only event.
