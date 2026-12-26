# Wave: entry 5472 (2026-12-26)

## 5472. modern xeon c6 idle state costs 190 microseconds exit latency making deep c states incompatible with microsecond scale inference serving on idle hosts — kernel developer measurement — https://www.spinics.net/lists/kernel/msg6023417.html

- Grade: B+ (kernel developer measurement)
- Bucket: cpu-idle-evidence. The deep idle cost exact: 190 microseconds per wake makes deep sleep states latency hostile for interactive inference — measured.
