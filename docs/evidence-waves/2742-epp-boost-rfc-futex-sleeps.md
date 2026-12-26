# Wave: entry 2742 (2026-12-26)

## 2742. short futex sleeps reset firmware frequency demand estimate: 63 per second in gaming, busy core at 2.43ghz versus 3.5 fmax — epp boost rfc raises 1 percent lows 29-38 percent at 1w — lpc measurement — https://lpc.events/event/20/contributions/2403/attachments/2133/4722/CPU%20frequency%20scaling%20for%20gaming%20workloads%20(LPC%202026).pdf

- Grade: A- (kernel-conference measurement with interleaved statistics)
- Bucket: cpufreq. The bursty-workload frequency-reset mechanism nailed with proper statistics: microsecond-scale sleeps continuously reset the firmware's demand estimate so bursty loads never earn their frequency — the exact shape of inference decode with its gpu-wait gaps. The upstream corrective (per-core epp boost for recently-busy cpus) is an rfc under maintainer review with the architecture still contested — no shipping kernel has the fix. Directly strengthens cppcepp's evidence base: the epp knob is the only currently-shipping lever on this mechanism, and the upstream debate confirms no configuration serves bursty workloads correctly.
