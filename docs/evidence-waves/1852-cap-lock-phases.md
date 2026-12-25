# Wave: entry 1852 (2026-12-25)

## 1852. reactive power capping primarily hurts prefill while clock locking throttles the entire request — the intervention timing determines which phase pays — phase-aware peak power measurement — https://doi.org/10.1145/3797905.3815788
- Grade: A- (peer-reviewed measurement)
- Bucket: gpu-power. The two levers' cost distribution mapped: caps bind only near peaks so prefill pays; locks bind uniformly so everything pays a little. Phase-aware scheduling can exploit the asymmetry — the correct lever depends on which phase your slo constrains. Complements the decode-energy finding: for ttft-constrained serving locking is expensive, for tpot-constrained serving capping is useless.
