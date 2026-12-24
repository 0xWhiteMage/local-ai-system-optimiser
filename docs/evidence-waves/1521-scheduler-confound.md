# Wave: entry 1521 (2026-12-24)

## 1521. storage scheduler behavior splits on the cpu-ssd bottleneck boundary: scheduler effects invert depending on whether cpu or device saturates first — nvme scheduler characterization — https://research.spec.org/icpe_proceedings/2024/proceedings/p154.pdf
- Grade: A- (systematic controlled characterization)
- Bucket: io-path. I/O scheduler evaluation has a hidden confound: at 4KiB blocks a single core can't saturate the SSD (CPU-bound) while 64KiB blocks can (device-bound) — scheduler rankings invert across the boundary. Published scheduler comparisons often measure the CPU bottleneck, not the device. Conclusions depend on which resource saturates first in the test harness.
