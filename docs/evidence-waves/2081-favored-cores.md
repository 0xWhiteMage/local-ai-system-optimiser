# Wave: entry 2081 (2026-12-25)

## 2081. favored-core hardware variance is fused per-chip: manufacturing variation means identical cores sustain different turbo frequencies — scheduler packs work onto them — intel/linux documentation — https://blog.linuxplumbersconf.org/2016/ocw/system/presentations/3813/original/plumbers_fcore_v2.pdf
- Grade: B+ (kernel developer documentation)
- Bucket: cpu-topology. The hardware-lottery mechanism at core granularity: even within one chip, cores differ in frequency capability — fused at manufacture. The os scheduler exploits this via priority metrics when supported. Explains part of cross-unit variance: per-core silicon quality varies. Another measurement confound for single-core benchmarks: which core you measure matters.
