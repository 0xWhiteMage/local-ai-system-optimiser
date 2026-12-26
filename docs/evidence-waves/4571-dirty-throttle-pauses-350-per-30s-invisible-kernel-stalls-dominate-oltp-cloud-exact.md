# Wave: entry 4571 (2026-12-26)

## 4571. io-less dirty throttle pauses reach approximately 350 per 30 seconds in cloud oltp databases as invisible kernel stalls that standard counters cannot see making writeback throttling a dominant hidden latency source — measurement — https://arxiv.org/abs/2609.12597

- Grade: B+ (controlled measurement, eBPF profiling)
- Bucket: linux-memory. The dirty throttle invisibility documented: intentional kernel pauses are invisible to standard i/o counters making writeback stalls undiagnosable without ebpf — 350 pauses per 30s. Invisible stalls. Dominant cost.
