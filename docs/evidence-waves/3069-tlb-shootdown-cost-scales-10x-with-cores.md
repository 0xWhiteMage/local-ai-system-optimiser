# Wave: entry 3069 (2026-12-26)

## 3069. tlb shootdown acknowledgment wait grows 10x from 2 to 16 cores: memory management operations interrupt all cores and scale with system size — kernel instrumentation measurement — https://www.doc.ic.ac.uk/~lvilanov/publications/files/pact11_didi.pdf

- Grade: A (peer-reviewed kernel measurement)
- Bucket: linux-memory. The hidden core-count tax documented: memory-unmapping operations are system-wide synchronization events — freeing memory on big machines costs more than on small ones, and busy servers pay constantly. Explains part of why memory-management behavior differs between small test systems and production scale. Virtual memory costs are a function of machine size.
