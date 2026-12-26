# Wave: entry 3331 (2026-12-26)

## 3331. reading proc statistics costs over 50x more on high-core-count systems: monitoring tools inherit kernel scaling problems invisible on small machines — measurement — https://collectl.sourceforge.net/SlowProc.html

- Grade: B+ (measured regression analysis)
- Bucket: measurement. The monitoring-scaling tax documented: kernel statistics interfaces serialize per-cpu data — cost scales with machine size not workload. Every monitoring agent pays it per poll per machine. Explains part of the cadvisor-rstat evidence: statistics collection is architecturally expensive at scale, not merely frequent.
