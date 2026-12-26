# Wave: entry 2992 (2026-12-26)

## 2992. dgx spark ships cpu pinned at max clock by nvidia stock service while the fan curve is gpu-temperature-driven: downclocking the gpu starves cpu cooling on the shared heatsink — measured thermal coupling — https://shawnbot.org/homelab/dgx-spark-thermal-control/

- Grade: B+ (operator measurement)
- Bucket: gb10. The thermal-coupling trap on target hardware: cpu and gpu share one heatsink but control loops treat them separately — cooling the gpu too well removes cpu cooling. Vendor ships performance governor pinned at boot. Thermal management on unified-memory platforms is a coupled system where per-component optimization backfires — another mechanism behind gb10 thermal variance across operators.
