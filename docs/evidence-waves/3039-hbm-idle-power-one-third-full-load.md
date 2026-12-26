# Wave: entry 3039 (2026-12-26)

## 3039. hbm consumes nearly one third of full-load power even at zero bandwidth utilization: memory power is mostly fixed cost, limiting idle power savings — chip-level measurement — https://past.date-conference.com/proceedings-archive/2021/pdf/1100.pdf

- Grade: A (peer-reviewed chip measurement)
- Bucket: energy. The memory fixed-cost floor quantified at the silicon level: bandwidth-scaling power savings are bounded because a third of hbm power never scales down — dram refresh and static costs dominate the idle draw. Explains why memory clock management shows modest returns and why capacity itself carries an energy cost independent of use. Power models must include the fixed memory term.
