# Wave: entry 1716 (2026-12-24)

## 1716. metal driver measurably wires down memory before gpu computation on apple silicon, costing significant time in moe inference — the unified-memory protection mechanism quantified — https://arxiv.org/pdf/2506.23635
- Grade: B+ (profiler-instrumented measurement)
- Bucket: apple-unified-memory. The mechanism behind Apple's GPU memory behavior observed directly: the driver wires pages before compute so they cannot be paged out — a protection mechanism for unified memory that costs real time in the critical path. Explains why the wired-limit sysctl matters so much on this platform: the driver's own wiring behavior compounds with the VM wired limit, and paging-out prevention is enforced regardless of user policy.
