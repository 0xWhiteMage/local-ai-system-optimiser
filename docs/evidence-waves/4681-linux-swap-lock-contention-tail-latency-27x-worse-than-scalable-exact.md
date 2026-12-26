# Wave: entry 4681 (2026-12-26)

## 4681. the linux swap system suffers lock contention during direct reclamation making tail latency up to 27x worse than a scalable redesign despite fast nvme arrays making swap software architecture the limiter — measurement — https://www.usenix.org/system/files/fast26-ahn.pdf

- Grade: A (peer-reviewed measurement, FAST)
- Bucket: linux-memory. The swap scalability failure: parallel swap hits lock contention in direct reclaim multiplying tail latency 27x independent of device speed — contention dominates. 27x tails. architecture-limited.
