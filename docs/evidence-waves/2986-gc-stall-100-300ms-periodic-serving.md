# Wave: entry 2986 (2026-12-26)

## 2986. serving stalls 100-300ms every 1.5 seconds from generation-2 gc cycle detection through large object graphs: warmup-then-freeze eliminates the scan of long-lived objects — upstream production documentation — https://github.com/sgl-project/sglang/pull/9241

- Grade: A- (upstream production documentation)
- Bucket: serving. The gc pathology characterized: cyclic gc through inference object graphs is pure overhead because model objects never die — the collector scans the immortal on every cycle. Freeze-after-warmup is the correct pattern: exempt what cannot be garbage. Python-runtime costs are architectural in serving, not incidental — replicated across sglang, dynamo, vllm, and tensorrt-llm guidance.
