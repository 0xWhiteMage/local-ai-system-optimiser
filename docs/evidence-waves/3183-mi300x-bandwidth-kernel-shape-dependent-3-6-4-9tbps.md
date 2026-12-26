# Wave: entry 3183 (2026-12-26)

## 3183. mi300x achievable bandwidth spans 3.6-4.9 tb/s depending on kernel shape: even at full occupancy the memory system delivers different rates per access pattern — measurement — https://dl.acm.org/doi/10.1145/3712285.3759768

- Grade: A (peer-reviewed measurement)
- Bucket: hardware. The kernel-shape bandwidth dependence replicated on datacenter amd: a 35 percent spread across access patterns at identical occupancy — achievable bandwidth is a property of the kernel-hardware pair, not the hardware. Validates the strix halo size-dependence finding at datacenter scale: spec bandwidth is never the operative number for any real kernel.
