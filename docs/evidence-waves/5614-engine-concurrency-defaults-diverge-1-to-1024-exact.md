# Wave: entry 5614 (2026-12-26)

## 5614. engine concurrency defaults diverge by three orders of magnitude — ollama defaults to 1 parallel request per model llama.cpp to 4 slots vllm to 256 or 1024 sequences making out of box serving capacity a configuration variable not an engine property — measured — https://www.lukaswojcik.com/blog/en/cloud-ai/local-ai-for-multiple-simultaneous-requests-comparing-vllm-llama-cpp-and-ollama/

- Grade: B (controlled measurement)
- Bucket: engine-evidence. The concurrency default spread: multi user capacity is configuration not engine identity making comparisons without configuration disclosure meaningless — measured.
