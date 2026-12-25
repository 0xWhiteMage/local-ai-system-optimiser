# Wave: entry 1977 (2026-12-25)

## 1977. gpu power efficiency is utilization-dependent not hardware-fixed: a100 draws substantial power at low utilization making it inefficient despite capability — h200 more consistent — cross-platform power measurement — https://sc26.supercomputing.org/proceedings/posters/poster_files/rpost249s2-file2.pdf
- Grade: B+ (poster measurement)
- Bucket: energy. Efficiency is an operating point, not a hardware property: the same gpu is efficient at high utilization and wasteful at low — matching the batch-1 power-cap-inertness evidence. Datacenter parts at small-batch inference are energy-inefficient regardless of their peak efficiency reputation. Right-sizing hardware to utilization level is an energy decision as much as a cost one.
