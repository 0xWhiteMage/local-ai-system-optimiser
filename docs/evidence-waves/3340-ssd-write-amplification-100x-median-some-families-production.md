# Wave: entry 3340 (2026-12-26)

## 3340. some ssd families experience median write amplification around 100x in production across 2 million drives: retention-avoidance background rewriting burns endurance invisibly — measurement — https://www.usenix.org/system/files/fast22-maneas.pdf

- Grade: A (large-scale field study)
- Bucket: storage. The hidden endurance tax documented: drives rewrite data to prevent retention errors even when idle — write amplification is drive-family-determined not workload-determined. Swap-on-ssd endurance calculations based on host writes underestimate real wear by orders of magnitude on affected families. Storage lifetime prediction requires knowing the drive behavior not just the workload.
