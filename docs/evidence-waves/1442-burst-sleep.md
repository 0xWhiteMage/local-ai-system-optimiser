# Wave: entry 1442 (2026-12-24)

## 1442. bursty datacenter workloads stress sleep-state selection: nine of fifteen google workloads toggle between short bursts and sleep costing tail latency or 10 percent missed power savings — warehouse-scale measurement — https://skanev.org/papers/iiswc14ep.pdf
- Grade: A (peer-reviewed production workload characterization)
- Bucket: power-management. The burst-sleep treadmill: most warehouse workloads alternate short activity bursts with sleep — stressing sleep-selection algorithms that can't know how long the sleep will last. Wrong guesses cost either tail latency (wake too slowly) or power (never sleep deeply). Power management in burst-driven systems is fundamentally a prediction problem with irreducible error.
