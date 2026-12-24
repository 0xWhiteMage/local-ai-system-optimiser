# Wave: entry 1444 (2026-12-24)

## 1444. inference nondeterminism cascades in reasoning models: batch size gpu count and gpu version cause up to 9 percent accuracy and 9000-token length variation even greedy — neurips study — https://proceedings.neurips.cc/paper_files/paper/2025/hash/f80094a824ba5912d4a2de169c404a40-Abstract-Conference.html
- Grade: A (peer-reviewed first systematic investigation)
- Bucket: determinism. Reproducibility is fragile in a way that compounds: non-associative floating-point means batch size, GPU count and GPU version all change rounding — and in reasoning models early-token rounding differences cascade into divergent chains of thought producing 9% accuracy and 9,000-token length variation even at greedy decoding. System configuration is a correctness variable for reasoning workloads, not just a performance one.
