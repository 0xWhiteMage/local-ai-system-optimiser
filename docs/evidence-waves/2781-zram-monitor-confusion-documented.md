# Wave: entry 2781 (2026-12-26)

## 2781. fedora users cannot tell zram from disk swap in system monitors: swappiness anxiety driven by misreading what the swap device is — operator documentation — https://discussion.fedoraproject.org/t/setting-vm-swappiness-1-by-default/147048

- Grade: C+ (operator documentation)
- Bucket: zram-zswap. The observability failure documented in the wild: users see swap in use, assume disk writes, and reach for swappiness — when the device is zram entirely in ram. The swappiness knob gets tuned based on misread telemetry. Before any swap tuning the first question is which device backs the swap — a diagnostic-ordering finding.
