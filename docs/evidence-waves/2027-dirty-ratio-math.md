# Wave: entry 2027 (2026-12-25)

## 2027. dirty_ratio default produces seconds-to-minutes of writeback debt on large-memory machines: 1.6gb dirty at default on 16gb ram equals 16 seconds of writeback at hdd speeds — kernel list analysis — https://lkml.indiana.edu/hypermail/linux/kernel/1612.1/03424.html
- Grade: B+ (kernel list technical analysis)
- Bucket: storage-io. The arithmetic that explains writeback stalls: default ratios were sized when memory was small and have become absurd as memory grew — the debt grows linearly with ram while drain rate stays fixed. On a 128gb inference host, default 20 percent dirty ratio is 25gb of potentially-stalled writeback. Byte-based caps exist precisely for this. Bounded, reversible, but correct values are device-dependent — advisory tier.
