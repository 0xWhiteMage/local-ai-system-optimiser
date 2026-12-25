# Wave: entry 2110 (2026-12-25)

## 2110. ollama does not batch: aggregate throughput at 8 concurrent equals single-stream on gb10 — vllm reaches 289-313 tok/s on identical hardware and models — same-harness measurement — https://forums.developer.nvidia.com/t/measured-inference-benchmarks-on-a-single-dgx-spark-same-harness-across-ollama-llama-cpp-and-vllm-notes-data-published/379766
- Grade: A- (controlled same-harness target-hardware measurement)
- Bucket: serving-config. The engine-concurrency difference measured on target hardware: ollama's 8-concurrent aggregate equals its single-stream figure — it processes serially. Vllm serves 4-5x the aggregate throughput. Engine selection for multi-user serving is not a preference; it is a 4-5x throughput decision. Users running ollama for shared serving are leaving most of the hardware idle.
