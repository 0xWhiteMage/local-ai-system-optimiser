# Wave: entry 2963 (2026-12-26)

## 2963. os interrupts happen on isolated cores despite isolcpus causing latency spikes up to 20 microseconds: isolation without nohz-full and rcu offloading is incomplete — measurement — https://florian.wiedner-clan.de/files/2022-jnsm.pdf

- Grade: A- (peer-reviewed measurement)
- Bucket: linux-scheduler. The partial-isolation trap: isolcpus alone fails because interrupts ignore scheduler isolation — kernel housekeeping reaches every core unless explicitly moved. Cpu isolation is a package deal: boot parameters, irq affinity, rcu offloading, and tickless operation must all align or the isolation is cosmetic. Validates read-only reporting over partial mutation: half-configured isolation is worse than none because it misleads.
