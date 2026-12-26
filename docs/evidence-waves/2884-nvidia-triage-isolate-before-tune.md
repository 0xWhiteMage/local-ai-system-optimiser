# Wave: entry 2884 (2026-12-26)

## 2884. nvidia vendor triage guidance: never tune collective routing or congestion settings until counters identify the bottleneck layer — aggregate numbers hide one slow rail, compare per-node per-rail — vendor documentation — https://networking-docs.nvidia.com/connnectxtriageguide/performance-topology-and-gpu-direct-triage

- Grade: A (vendor documentation)
- Bucket: networking. The vendor's own diagnostic discipline: measure before tuning, isolate the layer before touching knobs, and never trust aggregates — one slow rail hides inside healthy averages. Cluster performance work is localization work: the bottleneck is in exactly one of endpoint-send, endpoint-receive, or fabric, and each has different evidence. Tuning without localization is guessing with side effects.
