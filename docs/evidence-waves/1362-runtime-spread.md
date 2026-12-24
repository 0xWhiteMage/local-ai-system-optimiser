# Wave: entry 1362 (2026-12-24)

## 1362. inference runtime spread 62 percent on identical hardware and model: llama.cpp 62.4 versus gpt4all 38.4 tokens per second — ten-runtime measurement — https://dataku.ai/blog/tested-10-local-llm-runtimes-ollama-lmstudio-llamacpp
- Grade: B+ (controlled same-hardware same-model comparison, 10 runs each)
- Bucket: engine-variance. Engine choice alone spreads decode throughput 62% on identical hardware and identical quantized model — llama.cpp 62.4 t/s versus GPT4All 38.4, with server-architecture overhead costing Ollama ~18% versus its own llama.cpp core. Reproduces the engine-dominated finding at consumer scale: tokens-per-second numbers without a runtime label are meaningless.
