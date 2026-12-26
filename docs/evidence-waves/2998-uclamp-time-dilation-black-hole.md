# Wave: entry 2998 (2026-12-26)

## 2998. low-frequency execution creates time dilation: 1ms of task work is actually 25-30ms of real time at low frequency and capacity — utilization invariance hides the dilation from the scheduler — kernel analysis — https://lpc.events/event/18/contributions/1880/attachments/1412/3028/lpc_2024_response_time_qais_yousef.pdf

- Grade: A- (kernel conference analysis)
- Bucket: linux-scheduler. The frequency-latency coupling quantified inside the scheduler: low clocks stretch wall time far beyond what utilization metrics reveal — the scheduler black hole. Explains why frequency-floor effects dominate latency-sensitive cpu work: time literally dilates at low frequency. Another mechanism-level replication of the frequency-inversion evidence.
