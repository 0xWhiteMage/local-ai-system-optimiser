# Wave: entry 5865 (2026-12-26)

## 5865. gb10 driver update to 580.159.03 dropped inference from over 60 to 25 tokens per second with the gpu stuck at 565mhz under load while idle clocks read normal replicating the clock latch failure mode and the driver regression risk simultaneously — reproducible user measurement — https://forums.developer.nvidia.com/t/significant-loss-of-speed-after-the-update/371037

- Grade: B (reproducible user measurement)
- Bucket: gb10-evidence. Driver regression replication: updates can latch clocks halving inference speed making driver version verification after any update operationally critical — driver tier validated again.
