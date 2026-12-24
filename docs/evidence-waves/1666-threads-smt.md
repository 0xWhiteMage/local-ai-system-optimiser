# Wave: entry 1666 (2026-12-24)

## 1666. llama.cpp thread scaling defies the physical-core rule: throughput climbs through full vcpu count with 26 percent gain over physical cores, after a dip at first smt activation — thread sweep measurement — https://livebook.manning.com/learn/concepts/thread-count-sweep--technique/quantization-and-fast-inference
- Grade: B+ (measured with repetitions)
- Bucket: cpu-inference. The standard advice "pin threads to physical core count" fails measurement on Sapphire Rapids: throughput peaks at FULL vCPU count (+26% over physical-only), with a local minimum at first SMT-sibling activation. The optimum thread count is microarchitecture-specific and non-monotonic — random-order thread sweeps are the only honest way to find it. Another nail in universal affinity advice.
