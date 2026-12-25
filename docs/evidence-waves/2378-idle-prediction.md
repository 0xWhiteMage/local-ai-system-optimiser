# Wave: entry 2378 (2026-12-25)

## 2378. idle-state selection is prediction-based: menu governor predicts idle duration and picks depth — misprediction costs wake latency for zero power benefit — mechanism documentation — https://tu-dresden.de/zih/forschung/ressourcen/dateien/projekte/haec/powernightmares.pdf?lang=en
- Grade: A- (mechanism documentation)
- Bucket: power. Why idle behavior is erratic on bursty workloads: the governor guesses future idle duration — unpredictable bursts mean mispredictions, entering deep states before short idles. Wake latency is paid without the power saving having time to accrue. The cpugov evidence line extends: idle management, like frequency management, is prediction-based and fails on unpredictable loads. Inference's bursty cpu usage pattern is the worst case for both.
