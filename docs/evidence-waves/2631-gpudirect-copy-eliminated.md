# Wave: entry 2631 (2026-12-25)

## 2631. gpu direct eliminates copy time from serving pipeline: transport breakdown shows copy time only exists for non gdr paths — fine grained profiling measurement — https://arxiv.org/html/2305.03165
- Grade: B+ (controlled measurement)
- Bucket: network. The gpudirect benefit mechanized in serving: eliminating the host memory copy removes an entire pipeline stage. Copy avoidance is structural not incremental — explains why gdr support absence on gb10 (earlier evidence) caps distributed performance on exactly the hardware where unified memory should have made copies unnecessary.
