# Wave: entry 1879 (2026-12-25)

## 1879. system management interrupts preempt the entire machine invisibly: all cpus suspend during smm, the os cannot observe it, and one measured system took six smis per second — each high-latency event immediately followed an smi — gpu predictability measurement — https://www.cs.unc.edu/~anderson/papers/icpads23.pdf
- Grade: A- (peer-reviewed measurement)
- Bucket: measurement-methodology. The deepest invisible interference layer documented: firmware-level interrupts below the os entirely — no kernel tracer can see them, only msr counting. Tail latency spikes with no kernel-visible cause are smi candidates. Explains part of the measurement-gap taxonomy: lockdown hides ebpf, gpu-util hides throughput collapse, and smi hides firmware preemption. Some tail latency is literally unmeasurable from inside the os.
