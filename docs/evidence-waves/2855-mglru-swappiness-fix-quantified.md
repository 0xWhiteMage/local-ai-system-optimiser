# Wave: entry 2855 (2026-12-26)

## 2855. mglru swappiness fix measured: patched mglru beats classic lru on kernel build across almost all swappiness values — stock mglru shows little change across swappiness 1 to 200 confirming the bypass — kernel rfc measurement — https://www.spinics.net/lists/kernel/msg6376777.html

- Grade: A- (kernel rfc measurement)
- Bucket: linux-memory. The swappiness-bypass quantified and the fix measured: stock mglru reclaims nearly identically at swappiness 1 and 200 — the knob is disconnected — while the patched version both respects the knob and outperforms the classic lru across the range. Validates the read-only swappiness posture completely: the knob's meaning depends on which reclaim implementation the kernel runs, and upstream is still repairing the wiring.
