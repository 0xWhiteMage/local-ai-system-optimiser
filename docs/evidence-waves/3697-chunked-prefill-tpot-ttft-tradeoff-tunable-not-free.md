# Wave: entry 3697 (2026-12-26)

## 3697. chunked prefill with 512-token chunks lowers p99 tpot by 40.6 percent at a 16.7 percent median ttft increase: the decode-prefill interference trade is real but tunable not eliminable — measurement — https://spectrumofresearch.com/index.php/sr/article/download/58/58/119

- Grade: B+ (controlled measurement)
- Bucket: serving. The chunked-prefill trade-off quantified: protecting decode latency costs prefill latency because compute is shared — the technique moves the cost rather than removing it. Chunk size is the exchange-rate knob. Scheduling improvements are reallocations not free capacity.
