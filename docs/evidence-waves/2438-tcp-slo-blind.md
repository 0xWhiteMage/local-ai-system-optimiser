# Wave: entry 2438 (2026-12-25)

## 2438. tcp flow control is slo agnostic: latency increases beyond service level objectives under load — latency aware flow control required — measurement — https://doi.org/10.1145/3229538.3229541
- Grade: A- (controlled measurement)
- Bucket: serving-config. The transport-layer qos gap: tcp cannot protect latency under load — admission control must happen above it. Serving capacity cliffs connect: the capacity evidence showed latency exploding past capacity, and the transport offers no protection. Headroom is the only defense — replication of the admission-control evidence at the network layer.
