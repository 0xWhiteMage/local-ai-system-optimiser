# Wave: entry 1637 (2026-12-24)

## 1637. timer tick power is nonlinear in frequency: idle power minimized at mid-range 266-500hz, rising at both lower and higher frequencies because halt-state behavior changes — periodic timer analysis — https://yoav.net.technion.ac.il/files/2016/05/TickFailure.pdf
- Grade: A- (peer-reviewed measurement)
- Bucket: cpu-power. Even the kernel tick defies monotonic intuition: idle power hits its MINIMUM at intermediate frequencies, because low tick rates change halt-state behavior in ways that cost more power than the ticks themselves. Sub-millisecond latency via high tick rates can cost half the throughput in overhead. Compile-time HZ is another no-universal-optimum knob — and the relationship is not even monotonic.
