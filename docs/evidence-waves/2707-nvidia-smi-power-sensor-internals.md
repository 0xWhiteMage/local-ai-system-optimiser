# Wave: entry 2707 (2026-12-26)

## 2707. nvidia-smi power sensor internal mechanisms: readings are not instantaneous draw but filtered firmware telemetry with undocumented behavior — measurement infrastructure analysis — https://arxiv.org/html/2312.02741v2

- Grade: A- (peer-reviewed measurement infrastructure analysis)
- Bucket: measurement-methodology. The standard GPU power instrument examined: nvidia-smi power readings are firmware-filtered telemetry with undocumented internal behavior, not instantaneous draw — sub-millisecond power excursions invisible to the sensor are exactly the excursions power management reacts to. Every power-cap efficiency conclusion drawn from nvidia-smi readings inherits this filtering. Validates measurement through controlled energy integrals (the project's bench posture) over instantaneous dashboard readings.
