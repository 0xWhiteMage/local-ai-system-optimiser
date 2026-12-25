# Wave: entry 2417 (2026-12-25)

## 2417. apple metal recommended working set is a soft recommendation not a wall: mlx allocates well past 115gb on a 128gb machine — probe measurement — https://suryal.dev/articles/mlx-breaking-point.html
- Grade: B (operator measurement)
- Bucket: apple-silicon. The apple memory-safety gap confirmed again: nothing stops allocation at the vendor-recommended limit — the system runs unprotected into the kernel-panic region documented earlier. The macgpu headroom design remains the difference between serving and panic. Replication of the structurally-unsafe-by-default evidence with an allocation probe.
