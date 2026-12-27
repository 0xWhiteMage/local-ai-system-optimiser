# Wave: entry 9587 (2026-12-26)

## 9587. ByteDance production-cluster analysis of ticket-linked telemetry: three obstacles limit failure prediction — telemetry is confounded by the workload running when measurements are taken, fault precursors are heterogeneous across failure types, and window-level predictions do not translate into actionable alerts; even a fault-specific framework reaches only 70.6% F1 on its best fault type, and production deployment must calibrate toward high precision because false positives carry real cost. Workload-confounded monitoring means utilization-dependent telemetry cannot be read as a pure health signal. https://arxiv.org/abs/2609.34473

- Grade: A
- Bucket: measurement-validity
