# Wave: entry 1511 (2026-12-24)

## 1511. five-level paging cost went from 5.5 percent to noise across one kernel generation: zen4 measured 5.5 percent page-fault penalty, zen5 under 1 percent — kernel evolution measurement — https://lists.openwall.net/linux-kernel/2025/05/15/1548
- Grade: B+ (controlled kernel-developer measurements, both generations)
- Bucket: kernel-version. Kernel-performance concerns have expiration dates: 5-level paging cost 5.5% on page faults (Zen 4, 2024) but measures under noise (~1%) on Zen 5 with a current kernel — the concern was real and then it wasn't. Version-sensitive findings must be rechecked: yesterday's measured regression is today's noise, and tuning advice citing it is now wrong.
