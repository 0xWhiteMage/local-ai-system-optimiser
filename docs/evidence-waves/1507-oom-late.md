# Wave: entry 1507 (2026-12-24)

## 1507. the oom killer is reactive very late and sometimes wrong: reclaim failure triggers it after thrashing has already begun — linux mm at scale analysis — https://www.usenix.org/sites/default/files/conference/protected-files/srecon19apac_slides_down.pdf
- Grade: A- (large-scale production mm expertise)
- Bucket: memory-pressure. The kernel OOM killer's structural lateness: it triggers only after reclaim FAILS — meaning the system has already been thrashing. Memory hotness is obscured by hardware access bits so the kernel can't see the trouble coming. 'Very, very late to the party, and sometimes goes to the wrong party entirely' — proactive userspace memory management (the watchdog pattern) exists precisely because reactive kernel killing is too late.
