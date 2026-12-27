# Wave: entry 6389 (2026-12-26)

## 6389. user measurement finds cpu frequency continuing to fluctuate on gb10 even with autonomous mode disabled userspace governor and pinned min max frequency making manual frequency control structurally impossible because hardware owns the final clock — controlled user measurement — https://forums.developer.nvidia.com/t/how-to-fix-cpu-frequency-in-dgx-spark/367604/2

- Grade: B+ (controlled user measurement)
- Bucket: linux-evidence. Cpugov evidence hardened: gb10 cpu frequency is hardware owned beyond governor control making cpugov targets meaningless on this platform and validating detection over control — cpu frequency evidence.
