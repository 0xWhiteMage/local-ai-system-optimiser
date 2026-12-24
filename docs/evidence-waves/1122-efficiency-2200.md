# Wave: entry 1122 (2026-12-24)

## 1122. rtx 5090 efficiency optimum at 2200 mhz: 0.428 tok/s per watt, declining both higher and lower — q27 clock sweep — https://gist.github.com/PierpaoloPernici/1f875a2bb79b6ddd3a28d2aaa0f4bd84
- Grade: B+ (controlled sweep, excellent repeatability under 0.1% stddev, engine telemetry)
- Bucket: clocking-evidence. Exact locked-clock sweep on RTX 5090 decode: efficiency peaks at 2200 MHz (0.428 tok/s/W) and declines monotonically above (0.405 at 2500) — independent corroboration of the GB10 2200 MHz efficiency knee and the Headroom dataset's V/F-floor finding on a second architecture. Below-400W operation requires clock locking since the driver rejects power limits under 400W.
