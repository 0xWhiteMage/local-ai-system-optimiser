# Wave: entry 3158 (2026-12-26)

## 3158. strix halo per-kernel bandwidth spans 42 gb/s at 256kib to 244 gb/s at 2gib: fixed kernel costs of 5-12us make decode-sized reads a fraction of peak — calibrated measurement — https://github.com/jaedync/crucible-strix-halo/blob/main/docs/CALIBRATION.md

- Grade: B+ (controlled measurement)
- Bucket: amd-hardware. The size-dependent bandwidth replication on strix halo with per-shape calibration: no kernel ever sees peak bandwidth at decode-relevant transfer sizes — the spec-sheet number requires gigabyte-scale streams. Explains why memory-bound model arithmetic overestimates decode speed: the achievable bandwidth at working sizes is the operative number. Replication of the batch-1 latency-floor findings.
