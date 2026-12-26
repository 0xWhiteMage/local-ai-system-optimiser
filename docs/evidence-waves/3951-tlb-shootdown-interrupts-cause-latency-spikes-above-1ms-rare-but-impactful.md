# Wave: entry 3951 (2026-12-26)

## 3951. tlb shootdown interrupts cause rare but highly impactful latency spikes above 1 millisecond in packet processing systems: memory management operations interrupt unrelated latency-critical work — measurement — https://opendl.ifip-tc6.org/db/conf/cnsm/cnsm2021/1570741634.pdf

- Grade: A- (peer-reviewed measurement)
- Bucket: linux-memory. The tlb shootdown externality quantified: memory unmapping anywhere in the system broadcasts interrupts to all cpus — memory management is a system-wide latency interference source invisible to application monitoring. Tail latency has kernel-memory causes. Memory operations are broadcast events.
