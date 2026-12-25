# Wave: entry 2026 (2026-12-25)

## 2026. balance_dirty_pages throttling measured worthless on fast nvme: 26-40 percent io psi stalls while flusher caps at 578mb/s regardless — device had 1044mb/s spare — kernel mailing list measurement — https://www.spinics.net/lists/linux-fsdevel/msg332098.html
- Grade: A- (kernel developer measurement, reproducible)
- Bucket: storage-io. The writeback-throttle paradox on modern hardware: the dirty-page controller throttles writers hard while the actual writeback rate doesn't increase — pure stall with zero drain benefit because the bottleneck is the flusher pipeline not the device. Ratio-based defaults scale with ram (38gb dirty on a 384gb machine) while storage speed doesn't — the mismatch grows every hardware generation. Model downloads and dataset writes on inference hosts hit exactly this path. The correct fix is byte-based limits sized to the device — hardware-dependent, advisory shape.
