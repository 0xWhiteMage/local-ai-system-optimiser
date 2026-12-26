# Wave: entry 2712 (2026-12-26)

## 2712. widely cited ai inference energy estimates overstated 4-20x: median 0.31 wh per query for frontier models on h100 nodes under production assumptions — bottom-up framework — joule analysis — https://www.cell.com/joule/fulltext/S2542-4351(26)00114-5

- Grade: A- (peer-reviewed analysis)
- Bucket: energy. The energy-citation inflation documented: public estimates assume non-production settings — single-stream, underutilized hardware, no batching — and overstate reality 4-20x because production serving shares each forward pass across many requests. Energy per query is a utilization function before it is a hardware property. Test-time scaling changes the mix 13x — long queries dominate datacenter energy even at 10 percent share. Efficiency comparisons must state the utilization assumption or they are incomparable.
