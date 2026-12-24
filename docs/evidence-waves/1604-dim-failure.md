# Wave: entry 1604 (2026-12-24)

## 1604. dynamic interrupt moderation cannot find the optimal configuration under bursty traffic: heuristic tuning beat it 22 percent at the knee point — host network stack measurement — https://www.cs.cornell.edu/~ragarwal/pubs/understanding-latency.pdf
- Grade: A (peer-reviewed measurement)
- Bucket: networking. NIC adaptive interrupt moderation fails exactly where it is needed: bursty workloads defeat the heuristic, and a trivial traffic-aware static configuration beat DIM by 22% latency at the saturation knee. DIM improves throughput at high load but hurts tail latency; disabling it helps tails at low load but bottlenecks CPU earlier. Neither setting dominates — interrupt policy is an operating-point function of the traffic shape, and bursting inference traffic is precisely the adversarial case.
