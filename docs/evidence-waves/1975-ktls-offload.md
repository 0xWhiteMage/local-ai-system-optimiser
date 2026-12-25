# Wave: entry 1975 (2026-12-25)

## 1975. ktls hardware offload saves 25-51 percent of cpu on tls serving at full wire speed: connectx-class feature relevant to multi-node inference hosts — netdev measurement — https://netdevconf.info/0x14/pub/papers/29/0x14-paper29-talk-paper.pdf
- Grade: A- (controlled measurement on connectx hardware)
- Bucket: network. Tls termination is a real cpu cost at scale and hardware offload eliminates half of it — relevant to gb10 clusters serving encrypted api traffic and to any inference host behind tls. The offload is a nic capability question, present on connectx-class adapters already in these systems. Note the measurement nuance: at high connection counts everyone reaches wire speed — the savings are cpu not throughput. Capacity you get back is host cpu for the serving pipeline (which entry 1918 shows is ttft-critical).
