# Wave: entry 3688 (2026-12-26)

## 3688. kubernetes guaranteed pods share oom-score-adj negative-998 making all badness calculations negative which the kernel converts to 1: the oom killer kills the first scanned process regardless of memory use — production incident — https://lkml.iu.edu/hypermail/linux/kernel/2007.1/03776.html

- Grade: A- (production incident upstream fix)
- Bucket: linux-memory. The oom heuristic failure documented in production: a one-page pause process was killed while gigabyte consumers survived because the scoring arithmetic broke under uniform adjustment — victim selection is not reliably memory-proportional. Oom protection requires understanding the heuristic not just setting priorities. Confidence in oom behavior is misplaced.
