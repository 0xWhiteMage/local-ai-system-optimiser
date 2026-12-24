# Wave: entry 1412 (2026-12-24)

## 1412. tcp congestion control choice worth 13.7 percent throughput and 5x rtt: the best variant depends on network type — bbr wins 4g while cubic wins wifi — production measurement — https://doi.org/10.1109/icccn49398.2020.9209622
- Grade: A- (peer-reviewed measurement study corroborated by Alibaba CDN production data)
- Bucket: network-tuning. Congestion-control impact measured: simply switching TCP variants yields up to +13.7% throughput and 5x RTT reduction — but Alibaba's production data shows the winner is network-type-dependent (BBR on 4G, CUBIC on Wi-Fi). Another workload/environment-dependent networking knob: no universal congestion-control recommendation exists, so inference-serving hosts need measurement not dogma.
