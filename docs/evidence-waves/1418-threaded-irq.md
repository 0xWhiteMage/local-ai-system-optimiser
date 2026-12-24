# Wave: entry 1418 (2026-12-24)

## 1418. threaded interrupt handling trades predictability for schedulability: irq threads add context-switch latency and priority-assignment problems — fixed-priority limitation analysis — https://www.cs.unc.edu/~anderson/papers/rtlws12.pdf
- Grade: A (peer-reviewed real-time systems analysis)
- Bucket: interrupts. The threaded-interrupt dilemma formalized: threading IRQs increases responsiveness but adds context-switch latency to every interrupt and creates an unsolvable priority-assignment problem when a device serves mixed-priority consumers. Interrupt architecture is a latency-determinism tradeoff with no dominant configuration — mechanism-level corroboration for treating IRQ tuning as workload-specific.
