# Wave: entry 4974 (2026-12-26)

## 4974. rdma and gpu-direct transports incur 11-23 percent less latency than tcp for model serving with absolute overhead only 0.27-0.53ms versus 1.2-1.5ms making transport a measurable latency factor — measurement — https://arxiv.org/abs/2305.03165

- Grade: A- (peer-reviewed measurement)
- Bucket: serving-evidence. The transport tax exact: tcp adds roughly 1ms per serving hop versus rdma making fabric choice matter even for single-digit millisecond budgets — measured. multi-node relevant.
