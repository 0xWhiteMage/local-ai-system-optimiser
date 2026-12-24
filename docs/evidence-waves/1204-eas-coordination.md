# Wave: entry 1204 (2026-12-24)

## 1204. eas governors perceive low cpu load during gpu-heavy inference and downscale — the coordination failure measured — CORE MLSys — https://proceedings.mlsys.org/paper_files/paper/2026/file/136b9a13861308c8948cd308ccd02658-Paper-Conference.pdf
- Grade: A (peer-reviewed, rooted devices with sub-millisecond power instrumentation)
- Bucket: frequency-scaling. The CPU/GPU governor coordination failure measured directly: when inference tasks wait on GPU results, energy-aware scheduling perceives low CPU load and down-scales — but the CPU must be fast precisely when the GPU finishes, creating per-token stall cycles. GPU-heavy inference breaks the assumptions CPU governors are built on.
