# Wave: entry 2072 (2026-12-25)

## 2072. eevdf improves tail latency 37-41 percent but worsens median 23 percent versus cfs: the scheduler trades median for tail — controlled 5g measurement — https://liu.diva-portal.org/smash/get/diva2:1884324/FULLTEXT01.pdf
- Grade: A- (controlled measurement)
- Bucket: cpu-scheduler. The eevdf transition quantified as a distribution reshaping not a uniform improvement: tails improve dramatically, medians regress. Whether the kernel upgrade helps depends on which part of the distribution you care about — and eevdf tuning consistency is documented as difficult. More kernel-version-is-a-performance-variable evidence with a twist: even the direction of the effect depends on your latency objective.
