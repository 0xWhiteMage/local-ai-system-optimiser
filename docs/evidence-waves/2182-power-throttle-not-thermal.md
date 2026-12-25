# Wave: entry 2182 (2026-12-25)

## 2182. gpu power throttling occurs even at safe temperatures: tdp-limited frequency reduction is power-not-thermal — t4 measurement — https://doi.org/10.1109/hipcw66559.2025.00061
- Grade: A- (controlled measurement)
- Bucket: gpu-power. Throttle-reason decomposition: power capping inside the chip engages at any temperature when draw exceeds tdp — the frequency reduction operators attribute to thermals is often power management. Conflating the two misleads cooling investments. Decode's low utilization means power throttling rarely binds; prefill's compute intensity is where tdp hits — consistent with the phase-split power evidence.
