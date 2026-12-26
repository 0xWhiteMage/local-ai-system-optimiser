# Wave: entry 2853 (2026-12-26)

## 2853. kv compression preserves final answers while degrading the reasoning chains supporting them: correct answers and valid rationales survive at different rates — quantization less affected than eviction — controlled fixed-trace measurement — https://aclanthology.org/2026.findings-emnlp.350.pdf

- Grade: A (peer-reviewed measurement)
- Bucket: kv-cache. The evaluation-validity finding: final-answer accuracy systematically overstates compression quality because the answer can be right for wrong reasons — the answer-evidence gap. Eviction loses access to reasoning trace parts; quantization preserves coverage and degrades less. Compression evaluation must measure chain faithfulness, not just outcomes — another case of the standard metric measuring the wrong thing.
