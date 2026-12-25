# Wave: entry 2065 (2026-12-25)

## 2065. amd gpu reset fails exactly when needed: the reset path commands the smu, but the smu is what died — recovery is architecturally impossible on affected families — production incident analysis — https://robinsonlabs.ai/writing/slot-that-ate-the-card/
- Grade: B+ (detailed production postmortem)
- Bucket: reliability. The amd reset-bug mechanism exposed: the recovery mechanism depends on the component that failed — a circular dependency making software recovery impossible once the power-management controller hangs. Amd inference nodes can hang hard requiring physical intervention. Operational implication: remote amd inference nodes need watchdog hardware or accept manual-recovery risk. Platform-reliability asymmetry that doesn't appear in any benchmark.
