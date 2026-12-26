# Wave: entry 2932 (2026-12-26)

## 2932. kv eviction by prefilling-stage attention scores is inconsistent with actual decoding queries especially under tight budgets: the importance signal is measured at the wrong time — lookahead measurement — https://aclanthology.org/2025.emnlp-main.1732.pdf

- Grade: A- (peer-reviewed measurement)
- Bucket: serving. The measurement-timing flaw in cache eviction: importance estimated during prefill does not predict importance during decode — the eviction decision is made with information from the wrong phase. Any cache-management scheme using static importance inherits this error. Connects to the saliency-shift evidence: attention is dynamic, eviction is permanent, the mismatch is structural.
