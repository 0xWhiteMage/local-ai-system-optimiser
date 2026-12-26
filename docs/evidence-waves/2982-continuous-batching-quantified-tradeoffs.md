# Wave: entry 2982 (2026-12-26)

## 2982. continuous batching raises throughput 4.2 to 11.0 requests per second while cutting p99 ttft 2150 to 890ms versus static — production-trace controlled comparison — https://spectrumofresearch.com/index.php/sr/article/view/58

- Grade: B+ (controlled production-trace measurement)
- Bucket: serving. The batching-architecture magnitude quantified under production traces: iteration-level scheduling is worth 2.6x throughput and 2.4x tail latency over static — engine architecture dominates hardware tuning again. Validates the engine-choice-first posture: no os-level optimization approaches the magnitude of correct engine architecture selection.
