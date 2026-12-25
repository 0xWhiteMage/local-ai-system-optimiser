# Wave: entry 1919 (2026-12-25)

## 1919. host cpu choice affects gpu inference throughput measurably even with identical gpus: epyc versus xeon nodes with the same b200s differ consistently across models — host cpu is not neutral — signal65 measurement — https://signal65.com/wp-content/uploads/2026/02/Signal65-Insights_Improving-AI-Inference-with-AMD-EPYC-Host-CPUs.pdf
- Grade: B+ (vendor-adjacent controlled comparison)
- Bucket: interference. The host-cpu-matters thesis at datacenter scale: identical gpus deliver different throughput depending on the host cpu — frequency, memory bandwidth, and io capability of the host feed the gpu pipeline. Combined with 1918: the cpu side of gpu serving is a first-order performance component, not a negligible orchestration layer. Note vendor-adjacent funding — directional evidence only.
