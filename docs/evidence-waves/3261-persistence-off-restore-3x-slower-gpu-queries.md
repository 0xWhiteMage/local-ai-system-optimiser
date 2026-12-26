# Wave: entry 3261 (2026-12-26)

## 3261. with persistence mode off gpu snapshot restore takes 21.6 versus 6.8 seconds: every gpu query during initialization pays the idle-gpu reinitialization penalty — measurement — https://research.nodus-compute.ai/papers/several-models-per-gpu.pdf

- Grade: B (controlled measurement)
- Bucket: gpu-config. The persistence tax quantified in the restore path: even infrastructure tooling pays per-query reinitialization cost when persistence is off — the penalty is not just first-inference but every interaction with an idle gpu. A fifth independent validation of the persistence target value. The recommended opt-in keeps accumulating cross-system confirmations.
