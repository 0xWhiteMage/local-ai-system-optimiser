# Wave: entry 2106 (2026-12-25)

## 2106. gpu power draw is linear in load within the operating range: r-squared 0.71-0.94 across models — utilization is a usable power proxy until saturation — production measurement — https://jovans2.github.io/files/power_sloshing_isca_camera_ready.pdf
- Grade: A- (production measurement, isca)
- Bucket: gpu-power. The power-load relationship measured simple: linear until saturation — meaning power management scales predictably and utilization telemeters power honestly in the serving regime. Latency inflects nonlinearly at saturation while power stays linear: the cost of oversubscription is latency, not energy. Consistent with the energy-proportionality evidence and useful for capacity arithmetic.
