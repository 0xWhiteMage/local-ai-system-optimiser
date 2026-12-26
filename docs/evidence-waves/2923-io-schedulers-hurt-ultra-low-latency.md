# Wave: entry 2923 (2026-12-26)

## 2923. io schedulers either do not help or significantly increase request latencies while hurting throughput and energy efficiency on ultra-low-latency nvme — sub-10-microsecond storage outruns the scheduler — hotstorage measurement — https://www.hotstorage.org/2023/papers/hotstorage23-final1.pdf

- Grade: A- (peer-reviewed measurement)
- Bucket: storage. The scheduler-obsolescence finding: storage fast enough inverts the value of scheduling — reordering logic designed for millisecond disks costs microseconds the device no longer needs. On modern nvme, none is correct for latency; schedulers survive only for fairness and qos goals. Validates the project posture of io scheduler advice rather than mutation: the right answer is device-class-dependent.
