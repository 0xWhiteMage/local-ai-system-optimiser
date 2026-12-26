# Wave: entry 5797 (2026-12-26)

## 5797. gb10 mmap model loading remains 6.7x slower than eager loading even on linux 6.17 with startup readiness at 95 to 102 seconds versus 15 to 16 seconds replicated across 6 runs making the mmap penalty structural not kernel version fixable — controlled paired measurement — https://forums.developer.nvidia.com/t/apparently-mmap-is-still-slow-on-dgx-spark-on-linux-6-17/360538

- Grade: B+ (controlled paired measurement)
- Bucket: gb10-evidence. Mmap pathology replication three with kernel disconfirmation: penalty persists on linux 6.17 proving the platform memory architecture not the kernel version is the cause — eager loading hardened as correct gb10 practice.
