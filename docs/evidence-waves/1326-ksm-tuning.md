# Wave: entry 1326 (2026-12-24)

## 1326. ksm scanning cost measured at 1 percent cpu but default pages_to_scan is a demo value: meta needed 4000-5000 for real sharing — ksm production analysis — https://lwn.net/Articles/953141/
- Grade: A- (production engineering report, Meta)
- Bucket: ksm. KSM production reality: scanning overhead measured ~1% CPU in hypervisor benchmarks, but efficacy is tuning-gated — the default pages_to_scan=100 is documented as demo-grade and Meta needed 4000-5000 for real dedup on the Instagram workload. KSM's cost-benefit is entirely configuration-dependent: untuned it costs CPU for nothing, tuned it trades bounded CPU for real memory. Corroborates the KSM detection advisory's both-sides framing.
