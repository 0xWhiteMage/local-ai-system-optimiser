# Wave: entry 2413 (2026-12-25)

## 2413. cpu frequency resets after microsecond-scale sleeps: a few hundred microseconds of idle drops the operating point, which then persists for 8ms of busy time — kernel-level measurement — https://lpc.events/event/20/contributions/2403/attachments/2133/4722/CPU%20frequency%20scaling%20for%20gaming%20workloads%20(LPC%202026).pdf
- Grade: A- (linux plumbers conference, kernel-level measurement)
- Bucket: cpu-frequency. The frequency-droop mechanism nailed: inference's token loop has microsleeps (synchronization, io waits) — each resets the frequency, and recovery takes milliseconds. Decode iterates at sub-millisecond timescales, so the cpu never ramps. The mechanism evidence explaining why bursty decode under-clocks: the hardware's time constants are wrong for inference's duty cycle.
