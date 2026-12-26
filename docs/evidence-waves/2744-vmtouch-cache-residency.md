# Wave: entry 2744 (2026-12-26)

## 2744. vmtouch cache residency diagnostics: mincore-based measurement of which file pages are actually resident — touch evict lock modes — the page-cache visibility tool — https://hoytech.com/vmtouch/

- Grade: B (established measurement tooling)
- Bucket: measurement-methodology. The instrumentation gap for mmap-served models has a standard answer: mincore-based residency checking shows which fraction of a model file is actually in cache versus on disk — the difference between decode that streams from memory and decode that faults from storage. Model-loading warmth is measurable before benchmarking, and benchmark variance explained post hoc — tooling validation of the cache-state caveat in every mmap-inference measurement.
