# Wave: entry 3886 (2026-12-26)

## 3886. mglru response to swappiness is largely flat while traditional lru responds monotonically: models of both architectures validated against ebpf-measured reclaim at over 99 percent accuracy — measurement — https://doi.org/10.1145/3828523.3857058

- Grade: A (production-scale sigops measurement)
- Bucket: linux-memory. The swappiness-disconnection finding replicated at production scale: the canonical knob controls the legacy architecture but not the modern one — tuning guidance written for 2qlru is void on mglru systems. Kernel-generation determines which knobs work. Validates read-only swappiness posture.
