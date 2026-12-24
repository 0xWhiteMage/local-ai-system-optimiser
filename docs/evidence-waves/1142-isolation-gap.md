# Wave: entry 1142 (2026-12-24)

## 1142. os interrupts reach isolated cores causing latency spikes up to 20us; vanilla debian kernels lack nohz_full — jnsm limbo dance — https://www.net.in.tum.de/fileadmin/bibtex/publications/papers/gallenmueller_jnsm2022.pdf
- Grade: A (peer-reviewed low-latency measurement)
- Bucket: cpu-isolation. Even with isolcpus, OS interrupts fire on isolated cores causing latency spikes up to ~20µs — full isolation needs nohz_full plus rcu_nocbs plus irqaffinity as a set, and neither vanilla nor RT Debian kernels ship the required config. The gap between folk-advice (just isolate cores) and the measured requirement (recompile your kernel) is documented precisely.
