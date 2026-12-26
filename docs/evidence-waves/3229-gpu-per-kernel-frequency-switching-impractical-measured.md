# Wave: entry 3229 (2026-12-26)

## 3229. per-kernel gpu frequency switching is impractical because transition latency exceeds kernel duration: switching overhead outweighs all potential savings — measurement across quadro a100 gh200 — https://hdl.handle.net/10084/157076

- Grade: B+ (controlled measurement)
- Bucket: gpu-power. The dvfs granularity floor measured on accelerators: cuda kernel durations are shorter than frequency transition times — fine-grained frequency adaptation is architecturally impossible. Validates static clock ceiling approaches over dynamic per-phase scaling: the hardware cannot respond faster than the workload phases change. Time-interval tuning is the finest viable granularity.
