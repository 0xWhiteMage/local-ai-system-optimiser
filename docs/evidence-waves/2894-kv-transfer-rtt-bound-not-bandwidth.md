# Wave: entry 2894 (2026-12-26)

## 2894. kv cache transfer is rtt-bound not bandwidth-bound in geo-distributed deployments: block-wise transmission of non-contiguous paged memory collapses under high rtt like the tcp small-window problem — measurement — https://dl.acm.org/doi/10.1145/3748273.3749196

- Grade: A- (peer-reviewed measurement)
- Bucket: networking. The community assumption inverted: everyone assumed kv transfer was bandwidth-bound and bought faster interconnects — but the paged block-wise transmission pattern serializes small sends, making latency dominate. Physical bandwidth abundant yet effective throughput collapses. The transfer-protocol design determines the cost, not the wire speed — another case of mechanism over capacity.
