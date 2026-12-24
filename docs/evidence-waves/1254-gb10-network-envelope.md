# Wave: entry 1254 (2026-12-24)

## 1254. four-node gb10 cluster network envelope: decode traffic stays under 4 percent of 200gbps even at batch 32; rdma versus tcp changes token latency 2.0-7.1x — sc workshop characterization — https://csdl-downloads.ieeecomputer.org/proceedings/sc-w/2026/1221/00/122100a167.pdf
- Grade: A (peer-reviewed, 110 measurement cells, six node pairs, three transports)
- Bucket: clustering. Edge-cluster network characterization: link bandwidth is decisively NOT the bottleneck — decode traffic under 4% of 200 Gb/s at batch 32, zero congestion events in 110 cells on a factory-default switch — but latency is everything: RDMA versus TCP changes end-to-end token latency 2.0-7.1x. Small clusters should invest in latency (RDMA/transport) not bandwidth.
