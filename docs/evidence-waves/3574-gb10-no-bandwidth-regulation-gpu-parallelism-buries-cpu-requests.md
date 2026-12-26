# Wave: entry 3574 (2026-12-26)

## 3574. gb10 exposes no bandwidth allocation mechanism between cpu and gpu: bandwidth divides by requests in flight so gpu massive parallelism buries the small number of latency-critical cpu requests — measurement — https://arxiv.org/html/2611.01067v1

- Grade: A- (peer-reviewed measurement on target hardware)
- Bucket: gb10. The unified-memory arbitration asymmetry documented on target hardware: bandwidth allocation is demand-proportional not priority-aware — the gpu wins by default because it can keep thousands of requests in flight while cpu tasks issue few. System quietness is insufficient when the gpu itself is the noise source. Co-scheduling must throttle gpu memory demand explicitly.
