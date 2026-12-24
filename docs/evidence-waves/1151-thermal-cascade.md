# Wave: entry 1151 (2026-12-24)

## 1151. datacenter thermal cascading: at 41c ambient, cuda watchdog timeouts cause driver resets and 40 percent time reloading — SIGenergy thermal-aware scheduler — https://wangdan.people.ust.hk/Publication/sigenergy-eir-final164.pdf
- Grade: A (peer-reviewed, measured across ambient temperatures 28-41°C)
- Bucket: thermal-hysteresis. H100 inference under rising ambient: thermal throttle time grows 2% to 15%, but fast clock drops trigger CUDA kernel watchdog timeouts that reset the driver and clear VRAM — reloading consumes 40% of serving time at 41°C versus 5% at 28°C. The catastrophic thermal failure mode is not gradual slowdown but crash-reload cascading; power oscillates 0-450W through the cycle.
