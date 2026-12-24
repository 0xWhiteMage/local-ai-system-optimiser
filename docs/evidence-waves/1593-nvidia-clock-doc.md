# Wave: entry 1593 (2026-12-24)

## 1593. nvidia vendor documentation: floating clocks make kernels run at varying frequencies, destabilising measurements — locked clocks give determinism but lower average performance — tensorrt performance guide — https://docs.nvidia.com/deeplearning/tensorrt/10.x.x/performance/hw-sw-environment.html
- Grade: A (vendor documentation)
- Bucket: measurement. NVIDIA's own measurement guidance: floating clocks cause per-kernel frequency variation making performance measurements unstable and tactic selection nondeterministic; locking clocks gives determinism but sacrifices peak average throughput. The vendor explicitly declines to recommend either — confirming no universal configuration exists even at the vendor level. Benchmark methodology must state clock policy or numbers are incomparable.
