# Wave: entry 4950 (2026-12-26)

## 4950. frequency change requests are batched within a 500 microsecond reaction timer making frequency control inherently quantized not instantaneous — vendor documentation — https://builders.intel.com/docs/networkbuilders/power-management-enhanced-power-management-for-low-latency-workloads-technology-guide-1617438252.pdf

- Grade: A (vendor documentation)
- Bucket: linux-power. The control quantization: frequency requests batch into 500us windows making dvfs unable to track finer workload variation — quantized. structural. feedback loop limited.
