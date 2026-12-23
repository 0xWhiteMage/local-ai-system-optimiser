# Wave: entries through 523 (2026-12-24)

523. macOS mlock/cold-start null result (B+ multi-operator reproduction): first query ~5x slower even without prompt cache; --mlock keeps memory wired but has zero measurable latency effect — cold-start cost is not paging, unexplained upstream; wired-residency effects are subtler than the simple story
