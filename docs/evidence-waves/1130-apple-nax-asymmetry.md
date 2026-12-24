# Wave: entry 1130 (2026-12-24)

## 1130. apple vendor confirmation: prefill compute-bound gains from neural accelerators, decode bandwidth-bound — Apple ML research — https://machinelearning.apple.com/research/exploring-llms-mlx-m5
- Grade: A (vendor measurements, controlled M4/M5 comparison)
- Bucket: decode-prefill-asymmetry. Apple's own M5 benchmarking: TTFT gains large speedups from GPU Neural Accelerators while decode improves only 19-27% — bounded by memory bandwidth, not compute. The vendor itself confirms the prefill/decode asymmetry that organises all local-inference tuning: compute investments buy prefill, bandwidth investments buy decode.
