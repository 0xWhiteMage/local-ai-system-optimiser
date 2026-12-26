# Wave: entry 5595 (2026-12-26)

## 5595. periodic scheduling clock ticks drain battery 2-3 times faster than tickless idle because every interrupt prevents deep sleep making timer frequency an idle power fundamental — kernel documentation — https://docs.kernel.org/timers/no_hz.html

- Grade: A (kernel documentation)
- Bucket: idle-evidence. The tick power cost exact: timer interrupts prevent deep sleep making tickless idle mandatory for power — kernel documented.
