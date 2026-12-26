# Wave: entry 3146 (2026-12-26)

## 3146. formal negative result: thp degrades redis throughput 14.5 percent with p99 up 492 percent, oltp p99.9 plus 396 percent, 6x deadline misses real-time, and 38 percent memory overhead sparse — analysis — https://www.ijcaonline.org/archives/volume187/number131/chavali-ijca-2026-0d863fc2cc22.pdf

- Grade: A- (peer-reviewed formal analysis with measurements)
- Bucket: linux-memory. The strongest consolidated anti-thp evidence yet: four workload classes measured with formal cost model — conclusion that the always default is inappropriate for a majority of production server workloads presented as a formal negative result. Thp experimental tier further validated: the evidence against unconditional enablement is now overwhelming while targeted madvise benefits remain real.
