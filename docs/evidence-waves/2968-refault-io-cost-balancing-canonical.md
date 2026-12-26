# Wave: entry 2968 (2026-12-26)

## 2968. lru balancing reimplemented on refault io cost: swappiness becomes the relative io cost between swap device and filesystem so fast swap changes the correct reclaim balance — canonical kernel series with postgres demonstration — https://lwn.net/Articles/690069/

- Grade: A (kernel series documentation)
- Bucket: linux-memory. The swappiness semantics documented at source: it is not a preference knob but the administrator's declaration of relative io cost — correct values are hardware-determined (ssd versus spinning disk), and the kernel uses it to minimize total refault io rather than to express swapping enthusiasm. Most swappiness folklore treats it as a dial of willingness; the mechanism treats it as a measurement of the hardware.
