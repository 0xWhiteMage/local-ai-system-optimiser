# Wave: entry 3490 (2026-12-26)

## 3490. ssd read-write latency varies from 470 microseconds to 9.3 milliseconds across device generations in the meta fleet: swap performance is device-generation-dependent and endurance is a limited resource — measurement — https://dl.acm.org/doi/10.1145/3746651

- Grade: A (Meta production measurement, fleet-wide)
- Bucket: linux-memory. The swap-device heterogeneity documented at fleet scale: a swap configuration tuned on one ssd generation misestimates another by an order of magnitude — swap-as-capacity inherits hardware lottery. Compressed memory offers 40us p90 with small variance beating every ssd generation. The offload-backend choice is fleet-management not a static default.
