# Wave: entry 1769 (2026-12-25)

## 1769. nvme power management: fixed idle timeouts are the wrong abstraction because misprediction is cheap — device-calibrated control reduces ssd power up to 34.9 percent — nvmsa measurement — https://doi.org/10.1109/nvmsa71223.2026.11658870
- Grade: A- (peer-reviewed measurement)
- Bucket: storage-power. Another default-policy-is-wrong finding: timeout-based power management ignores that transition costs are millisecond-scale while idle savings are large. OS power policy for storage is built on an incorrect cost model — vendor-calibrated anchors beat both reactive and learned controllers. Inference machines with idle gaps pay unnecessary latency or unnecessary power depending on which side the fixed timeout errs.
