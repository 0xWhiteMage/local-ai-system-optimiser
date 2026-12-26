# Wave: entry 4672 (2026-12-26)

## 4672. decode gemms report 72 percent sm utilization yet half the matrix rows are empty because hopper gmma executes fixed 64-row fragments making utilization counters overcount useful work in small-batch decode — measurement — https://arxiv.org/abs/2609.12923

- Grade: A- (controlled measurement, H100 profiling)
- Bucket: gpu. The utilization counter structural overcount: hardware matrix fragments are fixed-size so small-batch decode reports high utilization while performing mostly empty-row arithmetic — 72 percent fake. fragments fixed. counter misleading.
