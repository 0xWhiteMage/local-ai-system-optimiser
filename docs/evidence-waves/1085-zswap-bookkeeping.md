# Wave: entry 1085 (2026-12-24)

## 1085. zswap bookkeeping is 40 percent of swap-in critical path; production fix cuts redis p99 18.5 percent — ACM SIGOPS ATC 2026 — https://dl.acm.org/doi/full/10.1145/3828523.3857053
- Grade: A (peer-reviewed, two-year production deployment)
- Bucket: swap-internals. Alibaba's production zswap deployment found roughly 40% of swap-in CPU spent on disk-oriented bookkeeping rather than decompression; encoding metadata in the page-table entry cut swap-in latency 6.6-19.9µs to 2.5-4.3µs and Redis P99 by up to 18.5% — zswap's costs are implementation artifacts being actively fixed upstream, not fundamental.
