# Wave: entry 2107 (2026-12-25)

## 2107. memory migration without thread migration achieves only average performance: placement must be joint — numa asymmetry measurement — https://files.usenix.org/s3fs-public/cdn/atc15-paper-lepers.pdf
- Grade: A (peer-reviewed measurement)
- Bucket: numa. The autonuma design flaw mechanized: migrating pages while threads stay put merely relocates the problem. Correct placement is a joint thread-memory decision — which is why the kernel's memory-only migration underperforms static correct placement. More mechanism evidence for the dynamic-correction-no static-placement-yes pattern.
