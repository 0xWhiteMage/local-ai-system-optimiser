# Wave: entry 2844 (2026-12-26)

## 2844. amd vendor inference guidance: lower core count cpus with high boost frequencies provided optimal performance for server scenarios — cpu performance critical even though bulk processing is gpu — vendor documentation — https://rocm.blogs.amd.com/artificial-intelligence/LLM%5FInference/README.html

- Grade: A (vendor documentation)
- Bucket: amd-platform. The vendor validates the cpu-frequency-serving connection: even on gpu-dominant inference, high-frequency cpus win server scenarios — the host-side serial path is latency-critical exactly as the cpugov evidence measured. Vendor-recommended hardware selection now includes cpu clock characteristics — the serving cpu matters in vendor guidance, not just operator folklore.
