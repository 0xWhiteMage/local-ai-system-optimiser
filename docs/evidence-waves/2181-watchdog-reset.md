# Wave: entry 2181 (2026-12-25)

## 2181. cuda kernel watchdog timeout resets the driver and clears vram: thermal throttle rapid clock drops can trigger it — inference stalls for full data reload — datacenter measurement context — https://wangdan.people.ust.hk/Publication/sigenergy-eir-final164.pdf
- Grade: A- (documented mechanism with measurement)
- Bucket: thermals. The thermal failure mode worse than throttling: fast temperature rises drop clocks quickly enough to trip the watchdog — driver reset, vram cleared, full model reload. Thermal management isn't just steady-state performance; it's a correctness-of-service issue. H100 shutdown at 95c triggers core reboot. Cooling adequacy is a serving-reliability requirement, not an efficiency nicety.
