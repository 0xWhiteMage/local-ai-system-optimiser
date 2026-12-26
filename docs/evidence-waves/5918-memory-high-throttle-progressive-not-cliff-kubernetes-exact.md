# Wave: entry 5918 (2026-12-26)

## 5918. kubernetes memory qos benchmark finds latency degrading progressively past memory high reaching over one second at just 19 mib above threshold with the throttling livelock resolved on kernels 5.9 plus making soft memory limits a progressive latency tax not a cliff — controlled benchmark kubernetes enhancement — https://github.com/sohankunkerkar/kep-2570-memoryqos-benchmarks/blob/main/README.md

- Grade: B+ (controlled benchmark)
- Bucket: linux-evidence. Memory high throttle profile measured: progressive degradation beginning immediately at threshold making soft limits unsuitable for latency sensitive inference confirming read only posture — memory cgroup evidence.
