# Wave: entry 2737 (2026-12-26)

## 2737. psi threshold semantics depend on swap type: maximum values 99 for slow hdd versus 60-70 for zram and ssd — only long-term exceedances are pathology, optimal settings individual — earlyoom operational documentation — https://github.com/rfjakob/earlyoom/issues/100

- Grade: B (operational documentation)
- Bucket: linux-memory. The caveat the doctor's psi detection correctly sidesteps: absolute psi values mean different things on different swap configurations — the same stall percentage is normal on one host and pathological on another, and brief spikes are normal everywhere. The detection thresholds chosen (full stalls over 10s or sustained over 5min) follow the long-term-exceedance principle the operational community converged on. Replication of no-universal-configuration at the pressure-signal layer: even the correct signal has host-dependent semantics.
