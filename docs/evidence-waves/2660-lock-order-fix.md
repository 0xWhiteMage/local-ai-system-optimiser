# Wave: entry 2660 (2026-12-25)

## 2660. locking tensors in decode use order yields 1.6-1.9x stock speed at 70 percent memory cap: mlock ordering fix across three model families — measurement — https://github.com/Moayad717/tell-the-kernel
- Grade: B+ (controlled measurement)
- Bucket: memory-management. The remedy measured: informing the kernel of access order through locking restores most performance even under memory pressure. But locking is engine implemented — users cannot apply it from outside. Evidence that the mmap cliff is solvable in principle, engine owned in practice.
