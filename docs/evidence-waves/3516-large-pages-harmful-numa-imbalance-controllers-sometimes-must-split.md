# Wave: entry 3516 (2026-12-26)

## 3516. large pages on numa systems can fail to deliver benefits or cause degradation by concentrating memory-controller load and reducing access locality: sometimes the only resort is splitting the offending hugepages — measurement — https://files.usenix.org/s3fs-public/cdn/atc14-paper-gaud.pdf

- Grade: A- (peer-reviewed measurement)
- Bucket: linux-memory. The thp-numa conflict documented at usenix: hugepages quantize placement at 2mb granularity so a page shared across nodes must live entirely on one — locality optimization and size optimization fight structurally. Even correct numa placement cannot fix a wrongly-placed hugepage because it cannot split. The two optimizations are not composable.
