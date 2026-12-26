# Wave: entry 2719 (2026-12-26)

## 2719. behind a simple read: linux io stack work and waiting decomposed — 2mib readahead window produces 231 large folios, covering full 128mib demand produces 32768 4kib folios instead — reproduction study — https://arxiv.org/html/2610.10137v1

- Grade: B+ (reproduction study, mechanism-level)
- Bucket: storage-io. The readahead-folio interaction measured: window size changes not just io size but the folio geometry of the page cache itself — large windows can paradoxically produce small folios. Model-loading performance depends on page-cache internal state that neither the io size nor the readahead parameter directly names. Mechanism evidence for why storage tuning advice transfers poorly: the parameter's effect is mediated by kernel-internal allocation behavior that varies with memory state.
