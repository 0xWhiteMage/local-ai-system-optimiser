# Wave: entry 3415 (2026-12-26)

## 3415. prefill latency varies below 0.1 percent across batch sizes while decode drops nearly an order of magnitude before halting at the bandwidth saturation plateau — measurement — https://dl.acm.org/doi/full/10.1145/3832810.3832894

- Grade: A- (peer-reviewed measurement)
- Bucket: decode-physics. The phase asymmetry quantified cleanly: prefill is already compute-saturated at batch one so batching changes nothing while decode amortizes bandwidth until saturation. The plateau point is the memory-capacity boundary. Confirms batch helps decode exactly until bandwidth saturates then never again.
