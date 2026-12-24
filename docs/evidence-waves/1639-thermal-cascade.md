# Wave: entry 1639 (2026-12-24)

## 1639. datacenter thermal cascades waste more time reloading than throttling: at 41c ambient, 40 percent of serving time is spent reloading after cuda watchdog resets versus 15 percent in throttle states — thermal-aware scheduling measurement — https://wangdan.people.ust.hk/Publication/sigenergy-eir-final164.pdf
- Grade: A- (peer-reviewed measurement)
- Bucket: thermal. The dominant thermal cost is not throttling but the failure cascade: rapid clock drops cause CUDA kernel watchdog timeouts that reset the driver and WIPE VRAM — forcing complete model reloads. At high ambient temperatures reloading consumes 40% of serving time. Ambient cooling capacity is a serving-capacity variable with a cliff edge, not a linear degradation.
