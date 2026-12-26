# Wave: entry 5003 (2026-12-26)

## 5003. 4-bit kv quantization achieves 2.7x goodput over bf16 because increased capacity retains reusable prefixes avoiding re-prefill making the benefit capacity-driven not decode-speed — measurement — https://aclanthology.org/2026.emnlp-industry.161.pdf

- Grade: A- (peer-reviewed measurement, production-derived traces)
- Bucket: serving-evidence. The kv quantization mechanism corrected: quantization wins by retaining prefixes not by decoding faster making its value workload-prefix-dependent — capacity mechanism. measured.
