# Wave: entry 6428 (2026-12-26)

## 6428. production kubernetes analysis finds the burstable oom score formula inversely weighting memory requests causing small critical system pods to be killed before large memory consumers making kernel oom ordering structurally wrong for mixed priority workloads — upstream issue analysis — https://github.com/kubernetes/kubernetes/issues/131169

- Grade: B+ (upstream issue analysis)
- Bucket: linux-evidence. Oom evidence structural: kill ordering penalizes small critical processes exactly when protection matters confirming kernel oom behavior as mismatching operator intent — oom evidence.
