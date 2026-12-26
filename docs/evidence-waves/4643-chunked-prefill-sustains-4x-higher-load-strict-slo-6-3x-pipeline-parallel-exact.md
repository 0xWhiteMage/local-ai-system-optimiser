# Wave: entry 4643 (2026-12-26)

## 4643. chunked prefill scheduling sustains up to 4x higher load than continuous batching and 3.7x more than vllm under strict latency slos reaching 6.3x for pipeline-parallel models from bubble elimination — measurement — https://www.usenix.org/system/files/osdi24-agrawal.pdf

- Grade: A (peer-reviewed measurement, OSDI)
- Bucket: serving. The chunked prefill payoff quantified at osd grade: piggybacking prefill chunks onto decode iterations eliminates prefill-decode interference multiplying slo-compliant capacity — 4x more load. interference removed. engine-owned.
