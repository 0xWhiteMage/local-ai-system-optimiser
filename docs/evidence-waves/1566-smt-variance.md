# Wave: entry 1566 (2026-12-24)

## 1566. smt-enabled inference serves more consistently at high model counts: variance reduction matters more than mean throughput at density — stac benchmark analysis — https://docs.stacresearch.com/system/files/resource/files/STAC%20-%20LSTM%20inference.pdf
- Grade: B+ (controlled industry benchmarking)
- Bucket: cpu-topology. SMT's consistency dimension: at 2x model counts, SMT-enabled configurations show much more consistent latencies despite small throughput differences — the variance profile differs even when means don't. Latency-critical serving evaluates configurations on tail behavior not mean throughput: SMT decisions have a variance dimension invisible in throughput benchmarks.
