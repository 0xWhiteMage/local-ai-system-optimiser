# Wave: entry 1490 (2026-12-24)

## 1490. refresh commands seize the memory controller queue: a refreshing rank blocks its entire command queue creating latency convoys — dram command-queue analysis — https://dl.acm.org/doi/10.1145/2485922.2485927
- Grade: A (peer-reviewed, ISCA)
- Bucket: memory-hardware. The refresh convoy mechanism: when a rank refreshes, the controller's command queue fills with commands waiting for that rank — blocking service to other ranks too. Memory latency spikes are periodic and structural in DRAM systems. Memory-intensive tail latency has a physical floor set by refresh geometry: not all jitter is software.
