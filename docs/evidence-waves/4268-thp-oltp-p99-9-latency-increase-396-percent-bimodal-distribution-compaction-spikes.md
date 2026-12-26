# Wave: entry 4268 (2026-12-26)

## 4268. thp increases oltp p99.9 latency by 396 percent while median unaffected creating bimodal distribution from compaction spikes: thp tail latency cost is hidden in averages — measurement — https://www.ijcaonline.org/archives/volume187/number131/chavali-ijca-2026-0d863fc2cc22.pdf

- Grade: A- (controlled measurement)
- Bucket: linux-memory. The thp tail latency quantified: median latency unchanged while tail explodes 4x making thp cost invisible in average metrics — thp is a tail problem. Median hides it. Compaction spikes dominate.
