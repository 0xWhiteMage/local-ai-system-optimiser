# Wave: entry 2061 (2026-12-25)

## 2061. mglru production imbalance required per-memcg correction at android scale: generational aging imbalance measurably harmed keepalive and ui latency — 30000 device-hours telemetry — https://doi.org/10.1145/3828523.3857058
- Grade: A (production scale, field telemetry)
- Bucket: memory-reclaim. Production-scale evidence that even mglru's design assumptions break in the field: generational imbalance required a correction patch, validated across 30k device-hours. Reclaim policy remains an active kernel development frontier — any os-level tuning built on current behavior is version-fragile. Supports the read-only posture: detect pressure, don't tune reclaim.
