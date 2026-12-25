# Wave: entry 2485 (2026-12-25)

## 2485. nps benefit requires careful process binding: extremely numa friendly test setup needed to show the 9 percent — typical applications may see nothing — vendor measurement — https://sp.ts.fujitsu.com/dmsp/Publications/public/wp-genoa-memory-performance-ww-en.pdf
- Grade: A- (vendor measurement)
- Bucket: numa. The fine print on numa tuning benefits: the measured gains materialize only when applications are carefully bound — the firmware setting alone does nothing for unmodified workloads. Numa optimization is end-to-end: firmware, os, and application must align. Validates the diagnostic-only posture: partial numa configuration (firmware only) is measured worthless.
