# Wave: entry 2050 (2026-12-25)

## 2050. llama.cpp numa distribute doubles prefill but leaves decode flat or worse on dual epyc: the phases need different numa strategies — controlled measurement — https://github.com/ggml-org/llama.cpp/discussions/11733
- Grade: B+ (controlled operator measurement)
- Bucket: numa. The phase-split evidence for numa: prefill is compute-scalable across sockets (2x), decode is latency-bound and gains nothing — so numa configuration cannot be optimal for both simultaneously. Matches the sync-ceiling evidence: decode on multi-socket cpu is synchronization-dominated regardless of placement. Any numa advice must be phase-aware, meaning workload-mix-dependent — advisory tier correct.
