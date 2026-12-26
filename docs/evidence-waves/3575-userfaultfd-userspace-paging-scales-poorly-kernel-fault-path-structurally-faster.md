# Wave: entry 3575 (2026-12-26)

## 3575. userfaultfd scales poorly with thread count reaching 175 microseconds per minor fault at 32 threads versus 10 for the kernel: userspace paging mechanisms carry structural ipc serialization costs — measurement — https://people.ece.ubc.ca/~sasha/papers/atc24-extmem.pdf

- Grade: A- (peer-reviewed measurement)
- Bucket: linux-memory. The userspace-paging cost quantified: round-trip ipc in the fault path makes userfaultfd orders of magnitude worse than kernel resolution under concurrency — application-controlled memory management pays for control with scalability. Kernel paging remains fastest even with mmap lock contention. Design trade is control versus cost.
