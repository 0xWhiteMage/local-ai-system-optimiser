# Wave: entry 4216 (2026-12-26)

## 4216. numa remote memory penalty never exceeds 20 percent even when all memory requests are remote: modern numa penalty is small making locality optimization low-value for single-threaded workloads — measurement — https://dl.acm.org/doi/fullHtml/10.1145/2814328

- Grade: A (peer-reviewed measurement)
- Bucket: linux-memory. The numa penalty reality documented: remote memory costs at most 20 percent for single-threaded access making numa locality optimization marginal compared to other factors — remote memory is not catastrophic. The penalty is bounded. Locality matters less than believed.
