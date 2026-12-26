# Wave: entry 2871 (2026-12-26)

## 2871. kv cache block size shows modest throughput sensitivity with 16-token blocks best measured: small factor compared to batching and chunking — empirical measurement — https://spectrumofresearch.com/index.php/sr/article/download/58/58/119

- Grade: B (controlled measurement)
- Bucket: kv-cache. The block-size knob measured as minor: allocation granularity matters far less than scheduling policy — the factors have a leverage hierarchy. Optimization effort ordering: batching architecture first, chunk sizing second, block size last. Small knobs with small effects are still workload-dependent in sign — but the magnitude barely justifies tuning.
