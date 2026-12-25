# Wave: entry 2174 (2026-12-25)

## 2174. unbalanced memory configurations produce unpredictable bandwidth: multiple interleave sets mean performance depends on which set is accessed — worst case diverges from average — vendor measurement guidance — https://lenovopress.lenovo.com/lp2283-balanced-memory-configurations-with-5th-generation-amd-epyc-processors
- Grade: A- (vendor measurement guidance)
- Bucket: hardware-config. The dimm-population performance trap documented by a vendor: memory bandwidth isn't a platform constant — it's a configuration outcome with a worst-case far below the average. Population balance across channels matters more than capacity for bandwidth-bound workloads. Inference hosts buying ram should populate for bandwidth first: all channels filled evenly beats more total capacity unevenly.
