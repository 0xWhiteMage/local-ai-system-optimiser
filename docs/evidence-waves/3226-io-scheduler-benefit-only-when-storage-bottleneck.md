# Wave: entry 3226 (2026-12-26)

## 3226. kyber lowers read latency 26 percent under write interference but loses performance when the ssd is not the bottleneck: io scheduler value is bottleneck-position-dependent — measurement — https://research.spec.org/icpe_proceedings/2024/companion/p167.pdf

- Grade: A- (peer-reviewed measurement)
- Bucket: linux-io. The io scheduler paradox resolved: scheduling adds value only when the device is the contended resource — otherwise it is pure overhead. Nvme inference hosts streaming weights at depth 1 rarely contend, which is why none wins single-workload measurements while kyber wins mixed ones. Scheduler choice is a contention-shape decision, not a universal one.
