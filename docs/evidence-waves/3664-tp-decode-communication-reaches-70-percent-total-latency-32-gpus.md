# Wave: entry 3664 (2026-12-26)

## 3664. decode communication grows to 70 percent of total latency at 32 gpus with neither tensor nor hybrid parallelism exhibiting strong scaling: latency stays flat or worsens beyond 16 gpus — measurement — https://sc25.supercomputing.org/proceedings/posters/poster_files/post253s2-file3.pdf

- Grade: A- (peer-reviewed measurement)
- Bucket: distributed. The scaling wall quantified on leadership hardware: matmul time decreases as expected with parallelism but communication grows superlinearly consuming all benefit — parallelism degree beyond the node boundary is counterproductive for decode. Communication time increases 10x from 4 to 32 gpus. Parallelism is not free capacity.
