# Wave: entry 5564 (2026-12-26)

## 5564. tensor parallelism generates 198 times more network traffic than pipeline parallelism on dual spark because all reduce runs twice per layer making tp traffic heavy but latency parallel — controlled measurement — https://andrewmyersai.substack.com/p/tp-vs-pp-on-two-dgx-sparks

- Grade: B+ (controlled measurement)
- Bucket: gb10. serving-evidence. The parallelism traffic exact: tp trades network bandwidth for latency parallelism making interconnect quality the tp enabler — measured.
