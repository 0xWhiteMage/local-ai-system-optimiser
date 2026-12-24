# Wave: entry 1360 (2026-12-24)

## 1360. sched_ext lavd outperforms eevdf for latency-critical workloads under interference: kernel-scheduler programmability changes tail behavior — telecom evaluation — https://urn.kb.se/resolve?urn=urn%3Anbn%3Ase%3Aliu%3Adiva-215060
- Grade: B+ (systematic academic evaluation with production-trace simulation)
- Bucket: scheduling. Linux scheduling is now loadable-policy territory: LAVD on sched_ext significantly reduces mean turnaround versus EEVDF under high load with interference — scheduler behavior is a kernel-version-and-configuration variable, not a fixed platform property. Tail-latency-sensitive inference inherits whatever scheduler the distro ships, and that choice is measurable.
