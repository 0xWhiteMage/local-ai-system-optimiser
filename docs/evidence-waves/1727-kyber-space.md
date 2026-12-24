# Wave: entry 1727 (2026-12-24)

## 1727. kyber io scheduler configuration tradeoffs measured systematically: up to 26.3 percent lower read latency under write interference but configurable to 35.9 percent lower read latency at the cost of 34.5-50.3 percent write throughput — icpe study — https://research.spec.org/icpe_proceedings/2024/companion/p167.pdf
- Grade: A- (systematic configuration-space exploration)
- Bucket: io-storage. The IO scheduler tuning space mapped: read latency and write throughput trade directly, and the beneficial configuration depends on filesystem and device. Kyber actively LOSES performance for throughput-bound workloads when the SSD is not the bottleneck — scheduler tuning can be net-negative even on fast hardware. No universal scheduler configuration exists, and the cost of the wrong one is up to half your write throughput.
