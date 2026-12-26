# Wave: entry 2970 (2026-12-26)

## 2970. tlb shootdown overhead grows linearly with core count: ipi cost 4x and acknowledgment wait 10x from 2 to 16 cores — memory unmapping is a broadcast tax on large systems — measurement — https://www.doc.ic.ac.uk/~lvilanov/publications/files/pact11_didi.pdf

- Grade: A- (peer-reviewed measurement)
- Bucket: linux-memory. The hidden scaling tax of memory management: every madvise, munmap, and page-table change broadcasts invalidations to every core sharing the address space — costs grow with system size. Multi-threaded inference processes pay shootdown taxes proportional to their thread count whenever allocators return memory. Explains part of why glibc arena behavior matters: allocation patterns determine shootdown frequency.
