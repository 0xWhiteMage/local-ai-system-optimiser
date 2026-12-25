# Wave: entry 1868 (2026-12-25)

## 1868. nccl ring collectives cost 6x more than direct one-shot collectives at small messages on spark clusters: 90 versus 17 microseconds at 10kib — host-relay staging dominates small-transfer latency — dgx spark networking measurement — https://github.com/christopherowen/dgx-spark-networking
- Grade: A- (operator measurement, reproducible package)
- Bucket: parallelism. The small-message tax on gb10 clusters quantified: without gpudirect rdma, staging through host memory dominates latency at decode-relevant message sizes. nccl's ring algorithm pays the staging cost per hop — direct one-shot collectives are 6x faster at small sizes. The gap narrows at 2mb because bandwidth dominates over latency. Decode-relevant tp traffic is small-message-dominated, so collective implementation is a first-order cluster performance variable on this hardware.
