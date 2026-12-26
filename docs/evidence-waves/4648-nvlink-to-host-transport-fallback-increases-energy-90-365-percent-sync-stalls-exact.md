# Wave: entry 4648 (2026-12-26)

## 4648. falling back from nvlink to host-side transports for tensor parallelism increases energy costs by 90-365 percent as gpu synchronization stalls leave hardware idle making interconnect quality an energy variable — measurement — https://research.tue.nl/en/studentTheses/12392179-4d88-4e20-b46a-ffee42a0b064

- Grade: B+ (controlled measurement, latency injection)
- Bucket: gpu. The tp energy dimension: poor interconnects cost energy not just latency because synchronization stalls burn power while idle making pcie tensor parallelism triply harmful — energy up 3.6x. sync stalls. interconnect critical.
