# Wave: entry 4063 (2026-12-26)

## 4063. ksm default scan rate of 100 pages per batch is insufficient for any real workload requiring 4000-5000 at meta: kernel defaults are calibrated for trivial sharing not production — measurement — https://lpc.events/event/17/contributions/1625/attachments/1320/2649/KSM.pdf

- Grade: A (production practitioner evidence)
- Bucket: linux-memory. The ksm tuning scale documented at meta: production dedup requires scan rates 40x default making out-of-box ksm nearly useless — memory sharing is a tuning-intensive feature. Ksm needs workload-specific calibration. Default ksm is decorative.
