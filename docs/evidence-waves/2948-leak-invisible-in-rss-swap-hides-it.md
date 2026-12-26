# Wave: entry 2948 (2026-12-26)

## 2948. llama-server leaks 5-12 mib per request invisibly: leaked memory written once never read gets swapped out within minutes so rss looks healthy — presents as unexplained swap consumption not memory growth — operator measurement — https://github.com/ollama/ollama/issues/18106

- Grade: B+ (operator measurement with methodology)
- Bucket: serving. The swap-hides-the-leak measurement trap: leak detection by rss fails on any host with swap because the kernel evicts exactly the never-accessed leaked pages — the leak presents as swap consumption instead. Explains why serving leaks evade monitoring: the metric everyone watches is the one the kernel corrupts. Memory-leak detection requires anon-plus-swap accounting, not rss.
