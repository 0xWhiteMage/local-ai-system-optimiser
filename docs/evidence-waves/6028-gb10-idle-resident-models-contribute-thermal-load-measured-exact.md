# Wave: entry 6028 (2026-12-26)

## 6028. measured user report finds gb10 package reaching low 90s celsius under sustained inference while gpu die reports mid 60s with loaded but idle models contributing significant thermal load validating both sensor blindness and residency cost evidence — measured user report — https://forums.developer.nvidia.com/t/dgx-spark-low-fan-speed-high-temps-device-very-hot/348760?page=4

- Grade: B (measured user report)
- Bucket: gb10-evidence. Thermal residency cost replicated: idle resident models heat the package while gpu sensors underreport making model unloading a thermal decision not just memory — thermal evidence hardened.
