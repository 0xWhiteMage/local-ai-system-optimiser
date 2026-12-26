# Wave: entry 3100 (2026-12-26)

## 3100. mmap fault-driven reads on gb10 reach only 0.67-8.32 gb/s depending on threads, collapsing to 0.02-0.48 gb/s with madv_random: the fault path is orders of magnitude below device capability — target hardware measurement — https://arxiv.org/abs/2612.15161

- Grade: B+ (measured on target GB10 hardware)
- Bucket: storage-io. The mmap loading floor measured on target hardware: fault-driven io is not a bandwidth path at all — readahead hints move it 20x and thread count 10x, but even the best case is 30x below the nvme device. Explains the mmap-cliff evidence mechanically: the fault path itself is the bottleneck before any eviction. Model loading via mmap is inherently limited regardless of storage speed.
