# Wave: entry 5913 (2026-12-26)

## 5913. peer reviewed osdi measurement finds prefill throughput saturating with even a single request while decode throughput scales roughly linearly with batch size making the two phases fundamentally different resource shapes and motivating chunked prefill batching — peer reviewed osdi measurement — https://apanwariisc.github.io/publications/osdi-2024-sarathi-serve/osdi24-sarathiserve.pdf

- Grade: A+ (peer-reviewed OSDI measurement)
- Bucket: measurement-evidence. Phase resource asymmetry canonical: prefill compute saturating at batch one versus decode memory scaling linearly making unified batching structurally wrong and disaggregation justified — serving architecture evidence.
