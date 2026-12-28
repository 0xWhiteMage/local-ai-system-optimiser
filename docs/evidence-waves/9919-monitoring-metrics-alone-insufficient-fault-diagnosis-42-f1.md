# Wave: entry 9919 (2026-12-26)

## 9919. HadoopMIF fault-diagnosis measurement pairing metrics and logs from the same monitoring windows: metrics collected within a monitoring window provide limited information for distinguishing fault types — metrics alone yield mean Cause Macro-F1 of only 41.89 percent, while joint metrics-plus-logs achieve 89.72 percent, an 11.49-point improvement over logs alone. Standard telemetry is structurally insufficient for fault diagnosis: the metrics most monitoring systems collect cannot separate fault causes even in aggregate, and the deficiency is invisible until logs are aligned to the same windows. Observability investment ordering matters — logs carry more diagnostic signal than the metrics usually prioritized, and metrics-only monitoring creates false confidence in diagnosability. Group cross-validation matters because collection-group leakage otherwise inflates apparent diagnostic performance. https://arxiv.org/abs/2612.41219

- Grade: A-
- Bucket: measurement-validity
