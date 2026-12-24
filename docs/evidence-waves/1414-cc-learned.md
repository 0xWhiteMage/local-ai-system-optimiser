# Wave: entry 1414 (2026-12-24)

## 1414. production congestion control selection at scale: learning-based per-connection selection outperforms any static choice — alibaba cdn deployment — https://ennanzhai.github.io/pub/nsdi25fall-aliccs.pdf
- Grade: A (peer-reviewed production deployment)
- Bucket: network-tuning. The endgame of congestion-control tuning: Alibaba's production CDN learned per-connection CC selection because no static choice wins across their network diversity — automated selection outperformed every fixed algorithm. When a knob is real but context-dependent, the production answer is measurement-driven selection, not a better static default — the same shape as the project's measurement-guided protection design.
