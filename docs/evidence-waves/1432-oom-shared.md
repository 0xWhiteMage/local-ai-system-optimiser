# Wave: entry 1432 (2026-12-24)

## 1432. the oom killer counts shared pages in full per process: forked worker pools holding the machine down are rarely the victim — badness anatomy — https://maxdoubin.com/oom
- Grade: A- (kernel-mechanism analysis with worked examples)
- Bucket: oom. Why the OOM killer picks surprising victims: badness = rss + swap + page-tables + adj scaling — and shared pages count in full for EVERY sharing process, so forked worker pools each carrying the same shared segment all score modestly while a smaller independent process scores worse. The thing holding the machine down is often structurally immune. Also: oom_score_adj is proportional to total memory (200 = a fifth of the machine whatever its size), and -1000-everywhere converts OOM into panic.
