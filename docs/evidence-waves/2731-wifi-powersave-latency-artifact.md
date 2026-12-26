# Wave: entry 2731 (2026-12-26)

## 2731. wifi powersave produces 120ms to 1 second latency spikes and massive bandwidth measurement differences: disabling universally correct for testing but the spikes are sometimes real — bufferbloat operational documentation — https://blog-cerowrt.bufferbloat.net/post/anomolies_thus_far/

- Grade: B (operational measurement documentation)
- Bucket: networking. The wifi power-save measurement trap documented: benchmarks run with power save on produce polluted latency distributions — spikes at test boundaries are artifacts, but sustained power save also genuinely inflates real-world latency. Both directions documented: it confounds measurement AND harms production latency-sensitive traffic. Validates the explicit-opt-in-only posture for wifi power saving: the saving is real power but the cost is real latency, and the trade is workload-shaped.
