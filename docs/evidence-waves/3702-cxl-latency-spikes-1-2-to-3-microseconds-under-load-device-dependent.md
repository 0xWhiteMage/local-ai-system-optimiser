# Wave: entry 3702 (2026-12-26)

## 3702. cxl memory latency spikes from 350ns idle to 1.2-3 microseconds under load with behavior varying across devices: emulated cxl underestimates real degradation making tiering evaluation hardware-dependent — measurement — https://dl.acm.org/doi/pdf/10.1145/3676641.3715987

- Grade: A- (peer-reviewed measurement)
- Bucket: linux-memory. The cxl loaded-latency reality documented: queuing delays hit some devices far harder than others so aggregate bandwidth numbers conceal per-device cliffs — cxl viability is device-specific not technology-generic. Emulation by numa-disable misleads evaluation. Real-hardware validation is mandatory for tiering claims.
