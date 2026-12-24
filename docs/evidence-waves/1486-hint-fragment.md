# Wave: entry 1486 (2026-12-24)

## 1486. advisory io hints implementation varies across filesystems: lustre supports cache hints but not io pattern hints making portable hint strategies impossible — parallel filesystem study — https://dl.acm.org/doi/10.1145/3733723.3733745
- Grade: A- (systematic cross-filesystem evaluation)
- Bucket: io-path. Even when applications provide correct hints, filesystem support fragments: Lustre implements cache hints but ignores I/O-pattern hints — the same fadvise call does different things on different filesystems. Advisory-hint strategies can't be portable: the hint consumer's implementation determines whether the advice matters.
