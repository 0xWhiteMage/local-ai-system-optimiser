# Wave: entry 7058 (2026-12-26)

## 7058. owner measurement finding model initialization on hdd backed storage taking 364 seconds versus 127 seconds for a raw sequential read of the same file because concurrent reads during startup cause seek contention making load times storage dependent — owner measurement ollama issue 12048 — https://github.com/ollama/ollama/issues/12048

- Grade: B (owner measurement)
- Bucket: memory evidence: model loading 3x raw read on hdd concurrent io — memory evidence.
