# Wave: entry 3000 (2026-12-26)

## 3000. strix halo measured bandwidth spans 71 to 245 gb/s depending purely on kernel shape: the widely-cited 215 gb/s real figure is wrong for well-shaped streams — small kernels at decode-relevant sizes achieve a fraction of peak — calibrated measurement — https://github.com/jaedync/crucible-strix-halo/blob/main/docs/CALIBRATION.md

- Grade: B+ (calibrated measurement)
- Bucket: amd. The shape-dependence quantified on target hardware: 3.5x bandwidth spread from thread geometry alone — measured bandwidth is a kernel property before it is a hardware property. Small matrix-shaped reads at 256kib-1mib get 42-106 gb/s: decode kernels never see peak. Explains cross-operator bandwidth disagreement and replicates the bytes-actually-moved principle.
