# Wave: entry 1937 (2026-12-25)

## 1937. virtualization exacerbates tail latency 2-4x and overcommitted clouds degrade performance up to 16x: hypervisor scheduler blindness, not llc contention, is the dominant mechanism — virtualized-environment measurement — https://doi.org/10.1109/tsc.2015.2464811
- Grade: A- (systematic measurement)
- Bucket: interference. The cloud-noise floor documented: shared-environment degradation is dominated by scheduler blindness rather than cache contention — the hypervisor cannot see what the guest needs. For inference serving in vms: the tail-latency amplification is structural, and bare-metal or dedicated instances are the only complete fix. Benchmarks run in cloud vms carry a noise floor that can swamp small tuning effects — measurement-environment awareness again.
