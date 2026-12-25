# Wave: entry 2243 (2026-12-25)

## 2243. backend choice on strix halo is workload-dependent not universal: vulkan wins decode 87.5 vs 77.2 tok/s but rocm wins prefill 1516 vs 1187 — same hardware same build — measured — https://github.com/tahircengiz/strix-halo-llm-benchmarks
- Grade: A- (controlled same-build measurement)
- Bucket: amd-inference. The backend question has no universal answer even on one machine: decode is bandwidth/latency-shaped (vulkan wins), prefill is compute-shaped (rocm wins). Which backend is correct depends on the workload mix — exactly the shape that keeps engine/backend choice advisory-only in the project. A third independent measurement of the decode-vulkan/prefill-rocm split confirms this is structural, not incidental.
