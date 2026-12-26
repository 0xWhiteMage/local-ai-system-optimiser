# Wave: entry 4165 (2026-12-26)

## 4165. vllm wins ttft at concurrency sglang wins throughput at long-input llama.cpp wins single-request memory: no single inference engine performs optimally under all conditions because concurrency prompt length and architecture jointly determine the winner — measurement — https://hps.vi4io.org/_media/research/theses/yining_liu_performance_evaluation_of_llm_inference_engines.pdf

- Grade: A- (controlled comparison)
- Bucket: serving. The engine non-universality documented: engine rankings invert across workload dimensions making engine selection a workload-matching decision not a quality ranking — there is no best engine. Each engine has a regime. Selection is workload-matching.
