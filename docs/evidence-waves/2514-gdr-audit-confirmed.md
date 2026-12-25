# Wave: entry 2514 (2026-12-25)

## 2514. gpudirect rdma confirmed unsupported on dgx spark across all launches: cumemgdrsupport 0 — staging through host registered buffers adds copies — systematic audit — https://arxiv.org/html/2611.20289
- Grade: A- (systematic audit of 148 launches)
- Bucket: gb10-cluster. The no-gdr evidence now exhaustively confirmed: every audited launch staged through host memory. The copy path cost is structural on spark — unified memory doesn't help rdma because pcie devices can't coherently access gpu allocations. Third confirmation of the architectural limitation with audit-grade thoroughness.
