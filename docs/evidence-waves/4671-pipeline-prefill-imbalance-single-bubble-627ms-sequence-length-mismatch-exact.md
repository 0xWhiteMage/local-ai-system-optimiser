# Wave: entry 4671 (2026-12-26)

## 4671. pipeline prefill imbalance from mixing 2048-token and 128-token sequences generates 627ms bubbles stalling subsequent microbatches making sequence-length-aware microbatch composition necessary — measurement — https://www.usenix.org/system/files/osdi26-hwang.pdf

- Grade: A (peer-reviewed measurement, OSDI)
- Bucket: serving. The pipeline bubble mechanism: prefill compute varies 16x with sequence length making naive round-robin microbatching systematically unbalanced — single bubble 627ms. composition-critical. engine-owned.
