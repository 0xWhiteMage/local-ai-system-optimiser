# Wave: entry 4110 (2026-12-26)

## 4110. even minimum oom score adjustment cannot protect production processes because badness adds memory footprint to the adjustment: large critical processes remain kill targets by design — measurement — https://doi.org/10.1145/3361525.3361534

- Grade: A (peer-reviewed kernel analysis)
- Bucket: linux-memory. The oom protection ceiling documented: badness score arithmetic means any sufficiently large process is a kill target regardless of priority adjustment making memory footprint itself the vulnerability — oom protection is size-capped. Big processes are targets. Adjustment cannot overcome footprint.
