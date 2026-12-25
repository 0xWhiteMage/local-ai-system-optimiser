# Wave: entry 2051 (2026-12-25)

## 2051. co-located avx inference throughput falls 49 percent by 3 instances while dram reaches only 76 percent of peak: conflict-driven stall amplification measured — hardware-counter analysis — https://doi.org/10.5753/eradse.2026.32781
- Grade: A- (hardware-counter controlled measurement)
- Bucket: cpu-inference. The co-location degradation mechanism quantified: llc conflict percentage rises and stall cycles per load event amplify — degradation precedes bandwidth saturation because row-buffer conflicts and cache contention tax every access. Execution-unit utilization increases while ipc falls — proof the pipeline is not the culprit. Co-located cpu inference instances interfere through the memory system, invisibly to utilization metrics.
