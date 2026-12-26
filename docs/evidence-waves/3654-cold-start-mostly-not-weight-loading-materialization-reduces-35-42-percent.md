# Wave: entry 3654 (2026-12-26)

## 3654. most of cold start is not spent loading weights so faster transfer leaves most latency in place: materializing cuda graphs and kv initialization offline reduces loading latency 42.5 percent and overall cold start 34.9 percent — measurement — https://dl.acm.org/doi/pdf/10.1145/3669940.3707285

- Grade: A- (peer-reviewed measurement)
- Bucket: serving. The weight-transfer misdirection documented: optimizing the network/disk path addresses a minority of cold-start cost while profiling and graph construction dominate — startup optimization is engine-architecture work not infrastructure work. Validates the cpu-bound startup findings.
