# Wave: entry 2951 (2026-12-26)

## 2951. ollama moved llama.cpp to subprocess isolation specifically to resolve memory leak and stability defects: process boundaries as leak containment is deliberate vendor architecture — upstream design documentation — https://github.com/ollama/ollama/pull/3218

- Grade: A- (upstream design decision)
- Bucket: serving. The architectural leak-mitigation pattern documented: when leaks cannot be eliminated, process isolation converts them into restartable units — the leak still happens but its blast radius is bounded. Validates the periodic-restart operational posture as vendor-endorsed design rather than folklore: process lifetime management is memory management for leaky serving stacks.
