# Wave: entry 2985 (2026-12-26)

## 2985. without nvidia-persistenced gpus remain in p0 at 36w never entering idle because driver deinitialization resets state: persistence is required for correct frequency scaling not just startup latency — vendor documentation plus operator measurement — https://docs.nvidia.com/deploy/driver-persistence/latest/overview.html

- Grade: A (vendor documentation with operator corroboration)
- Bucket: gpu. The persistence-mode dual function documented: it is both a latency optimization (1-3 second ecc scrubbing per initialization) and a power-state correctness requirement — without it the gpu can never idle. Linux idle power 2.5x windows in operator measurement. Validates the persistence target as recommended: vendor-documented mechanism with bounded cost and full rollback.
