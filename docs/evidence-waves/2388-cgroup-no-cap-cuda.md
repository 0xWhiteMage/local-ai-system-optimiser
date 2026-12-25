# Wave: entry 2388 (2026-12-25)

## 2388. cgroup memory limits do not cap cuda allocations on gb10: 3gb cuda allocation passes through 1.5gb memorymax — driver memory not charged to cgroup — measured — https://github.com/aliaholes/gb10-field-notes
- Grade: A- (operator measurement)
- Bucket: gb10-memory. The container-isolation gap on unified memory: cuda driver allocations bypass cgroup accounting entirely — memory limits are decorative for gpu workloads. Critical deployment fact: containers don't sandbox gpu memory on gb10. Complements the cgroup-detection integration — a second, sharper cgroup gotcha specific to unified-memory nvidia hosts.
