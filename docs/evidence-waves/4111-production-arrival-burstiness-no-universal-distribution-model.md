# Wave: entry 4111 (2026-12-26)

## 4111. production llm serving arrivals are bursty with no universally best distribution fit: gamma and weibull beat poisson but the best model varies by window making arrival modeling non-stationary — measurement — https://www.usenix.org/system/files/nsdi26-xiang-servegen.pdf

- Grade: A+ (nsdi production measurement)
- Bucket: serving. The arrival model instability documented at production scale: arrival patterns are bursty and the best statistical model changes over time meaning capacity planning cannot rely on any fixed traffic model — workload prediction is non-stationary. Traffic models expire. Burstiness is the only constant.
