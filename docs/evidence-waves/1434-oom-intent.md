# Wave: entry 1434 (2026-12-24)

## 1434. the oom badness heuristic was rewritten for predictability: rss and swap replaced total_vm specifically so the most-memory-freeing task dies — upstream commit — https://github.com/torvalds/linux/commit/a63d83f427fb
- Grade: A (kernel upstream commit documentation)
- Bucket: oom. OOM-heuristic design intent documented: the badness rewrite explicitly targets simplicity and predictability — kill the task whose death frees the most memory while respecting userspace tuning. Even the upstream-designed heuristic is a compromise between memory reclamation efficiency and victim fairness — validating the project's protection-through-reservation approach over reliance on killer behavior.
