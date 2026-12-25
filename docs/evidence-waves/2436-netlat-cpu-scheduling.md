# Wave: entry 2436 (2026-12-25)

## 2436. linux network tail latency root cause is cpu resource management not packet processing: addressing scheduler misattribution improves performance up to 5.3x — sigcomm measurement — https://www.cs.virginia.edu/~ktq4vj/files/SIGCOMM_Understand_Latency.pdf
- Grade: A (sigcomm peer-reviewed)
- Bucket: cpu-frequency. The network-inference interaction mechanism: millisecond network tail latency comes from how the host schedules cpu for networking, not the network itself. Inference api servers inherit this — token streaming latency is partly a cpu-scheduling artifact. Interrupt tuning under unpredictable arrivals is ineffective; scheduler behavior dominates. Cross-validates the cpu-frequency evidence into the network path.
