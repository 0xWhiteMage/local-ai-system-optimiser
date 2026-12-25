# Wave: entry 2551 (2026-12-25)

## 2551. linux scheduler overload on wakeup bug: sleeping threads wake onto overloaded cores while idle cores exist — decade of wasted cores — measurement — https://doi.org/10.1145/2901318.2901326
- Grade: A (peer-reviewed measurement)
- Bucket: cpu-scheduling. The canonical linux scheduler pathology: an optimization introduced systematic misplacement lasting a decade in production — threads wake onto busy cores with idle cores available. Kernel scheduler behavior cannot be assumed correct or optimal — measured validation is the only ground truth. Supports the automation-distrust evidence at the scheduler layer.
