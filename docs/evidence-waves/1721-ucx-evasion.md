# Wave: entry 1721 (2026-12-24)

## 1721. vllm production memory leak root-caused at mistral: 400mb per minute growth traced to ucx mmap hooking intercepting all mmap calls via got patching, invisibly bypassing ld_preload debug hooks and disabling itself under valgrind — mistral ai investigation — https://mistral.ai/news/debugging-memory-leak-in-vllm/
- Grade: A (production root-cause analysis by major operator)
- Bucket: measurement. A measurement-blindness story of the first order: the leak's mechanism actively evaded every standard investigation tool — GOT patching defeated LD_PRELOAD hooks, and the hooking auto-disabled when Valgrind was present. Memory growth invisible to the very tools meant to find it. Corroborates the ledger's deepest pattern: observability infrastructure itself lies, and the only trustworthy signals are end-state counters (RSS growth) rather than intercepted intermediates.
