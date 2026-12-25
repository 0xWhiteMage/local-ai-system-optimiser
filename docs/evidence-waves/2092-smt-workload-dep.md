# Wave: entry 2092 (2026-12-25)

## 2092. smt benefit is workload-dependent with ipc cost near 50 percent: one benchmark gains 2-3 percent, another 27 — peak efficiency at 2000mhz not maximum frequency — systematic sweep — https://doi.org/10.1109/intcec70253.2026.11764596
- Grade: A- (systematic controlled sweep)
- Bucket: cpu-topology. The smt question answered with numbers: throughput gains exist but are workload-specific, while per-thread ipc halves — so latency-sensitive threads are always hurt. For inference the serial cpu path (tokenization, scheduling) is latency-sensitive: smt siblings sharing its cores cost it directly. Also: halved-core configurations ran hotter than full-core — thermal assumptions invert. Energy efficiency peaked below maximum frequency — the frequency-efficiency knee replicated on xeon.
