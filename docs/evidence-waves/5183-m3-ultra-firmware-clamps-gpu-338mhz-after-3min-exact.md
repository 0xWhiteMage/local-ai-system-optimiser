# Wave: entry 5183 (2026-12-26)

## 5183. m3 ultra firmware clamps the gpu to 338mhz after three minutes at 141-151w cutting decode from 27.5 to 2.2 tokens per second even though fans never exceed 70 percent — measurement — https://omar.sg/mac-studio-firmware-gpu-limiter/

- Grade: B+ (controlled measurement, reproducible)
- Bucket: macgpu-evidence. The mac thermal wall exact: sustained llm load triggers firmware clamping before fan response making stock cooling policy insufficient for sustained inference — measured. 12x decode cost.
