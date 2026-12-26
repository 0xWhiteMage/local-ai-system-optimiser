# Wave: entry 3120 (2026-12-26)

## 3120. extended reasoning chains reduce accuracy: overthinking increases output variance creating an illusion of improvement while undermining precision — neurips measurement — https://proceedings.neurips.cc/paper_files/paper/2025/file/fc067ac218430c409d6f65403328f740-Paper-Conference.pdf

- Grade: A (peer-reviewed measurement)
- Bucket: serving. The test-time-scaling inversion documented: longer generations cost quadratically more (longer decode plus larger kv) while actively reducing quality — the reasoning-length knob is not more-is-better. Serving cost models must account for the fact that the expensive tokens may be negative-value tokens. Capacity planning for reasoning workloads inherits an accuracy-compute inversion.
