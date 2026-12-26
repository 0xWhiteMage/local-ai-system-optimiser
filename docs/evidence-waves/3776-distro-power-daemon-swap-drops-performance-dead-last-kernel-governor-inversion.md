# Wave: entry 3776 (2026-12-26)

## 3776. fedora switching power-profiles-daemon for tuned-ppd dropped the distribution to worst-in-class performance while reverting restored it: a kernel bug makes powersave-with-epp faster than performance governor — measurement — https://discussion.fedoraproject.org/t/tuned-ppd-worsens-performance-and-efficiency-vs-power-profiles-daemon/199402

- Grade: B (distribution measurement, phoronix benchmarks)
- Bucket: linuxpower. Direct evidence on the experimental linuxpower tier: even distribution-maintained power management daemons produce inverted outcomes because intel_pstate powersave-plus-epp outperforms the performance governor through a kernel bug — the meaning of power profile names does not match their behavior. Profile selection is platform-kernel-version-dependent. Experimental placement and the refusal to race existing power services both confirmed correct.
