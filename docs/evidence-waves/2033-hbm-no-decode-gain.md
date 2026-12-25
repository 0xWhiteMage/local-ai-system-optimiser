# Wave: entry 2033 (2026-12-25)

## 2033. plus 26 percent hbm bandwidth yields zero decode gain on v100 serving: decode is not bandwidth-limited in practice — while the 1290mhz compute cap costs 9 percent prefill — controlled field report — https://github.com/nvdriver/nvdriver/issues/367
- Grade: A- (controlled a/b with drift re-measurement)
- Bucket: gpu-clocks. The decode-bandwidth assumption directly refuted on hardware: a quarter more measured hbm bandwidth changed nothing in decode, while compute clock loss cost prefill measurably. Decode in practice is latency-and-overhead-bound, not bandwidth-saturated — consistent with the stall-not-bandwidth cpu evidence and the 44-cell memory-floor study. Implication: memory-clock locking for decode gains is hardware-and-workload-specific, validating the prohibition on persistent memory-clock locking as a universal recommendation.
