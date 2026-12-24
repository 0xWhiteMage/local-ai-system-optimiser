# Wave: entry 1447 (2026-12-24)

## 1447. psi full-stall is the thrashing signal: some-stall means waiting but full-stall means all productive work stopped — kernel documentation — https://docs.kernel.org/accounting/psi.html
- Grade: A (kernel-official documentation)
- Bucket: measurement. Pressure Stall Information semantics: 'some' measures time any task stalls on a resource, but 'full' — all non-idle tasks stalled simultaneously — is the thrashing signal where CPU cycles genuinely waste. The total-stall-time counter catches latency spikes invisible in the averages. Memory pressure detection done right distinguishes degraded from stopped: the memory watchdog's design pressure-scanning is the correct primitive.
