# Wave: entry 2759 (2026-12-26)

## 2759. 8-node dgx spark rack measured at the wall: 1412w average 1457w peak on heaviest load with 2200mhz caps — a little over what a 15a strip should carry — production cluster power measurement — https://al-engr.com/inference-box.html

- Grade: B+ (production measurement, long-running)
- Bucket: gb10-cluster. Rack-scale power reality: eight capped sparks plus switches nearly saturate an ordinary 15a circuit at peak — power delivery becomes the binding constraint before thermals or bandwidth at rack scale, and the clock cap is what keeps it inside the strip rating. The cap is infrastructure-enabling at cluster scale, not just efficiency: uncapped this rack trips the circuit. Also documented: gpu-memory rdma reaches 392gb/s across two ports while ordinary memory shares one pcie link at 231 — the asymmetric fabric shapes what data placement is worth.
