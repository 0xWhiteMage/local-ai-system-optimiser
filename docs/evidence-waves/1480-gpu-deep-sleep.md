# Wave: entry 1480 (2026-12-24)

## 1480. gpu power-down is deep and restart is slow and sequenced: memory subsystem pll relock ecc initialization and module-by-module power-up — driver-level explanation — https://stackoverflow.com/questions/45360006/what-does-persistence-mode-actually-do-which-reduces-cuda-startup-time
- Grade: B (expert practitioner explanation, consistent with vendor docs)
- Bucket: gpu-mechanics. What GPU sleep actually means: power-down shuts off memory clocks, core clocks, PLLs, even whole chip regions — restart requires sequenced power-up with hardware settling times, PLL relocks, and ECC-state memory initialization. The idle-power/latency tradeoff is hardware-deep: 'idle' GPUs in low states are genuinely off, and waking is a boot process.
