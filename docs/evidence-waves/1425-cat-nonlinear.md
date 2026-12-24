# Wave: entry 1425 (2026-12-24)

## 1425. memory bandwidth partitioning effectiveness is highly nonlinear: slowdown varies 17x to 2.8x depending on allocation — cache allocation technology evaluation — https://www.cis.upenn.edu/~linhphan/papers/rtas19-CaM.pdf
- Grade: A (peer-reviewed real-time systems measurement)
- Bucket: partitioning. Intel CAT/MBA partitioning measured: allocation granularity matters nonlinearly — a task's slowdown varies 17.06x vs 2.84x depending on bandwidth-partition allocation, with diminishing returns beyond a threshold. Hardware partitioning works but the control space is discrete and nonlinear: naive partition allocation can leave most interference intact.
