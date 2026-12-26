# Wave: entry 3527 (2026-12-26)

## 3527. context parallelism achieves 93 percent parallelization efficiency for million-token prefill across 128 gpus because kv communication overlaps attention compute even on medium-bandwidth networks — measurement — https://proceedings.mlsys.org/paper_files/paper/2025/file/78834433edc3291f4c6cbbd2759324db-Paper-Conference.pdf

- Grade: A- (peer-reviewed measurement)
- Bucket: distributed. The long-context scaling result documented: prefill attention is communication-tolerant because compute density allows overlap — 3gb/s per rank suffices where decode-shaped traffic fails. Confirms the phase-dependent interconnect asymmetry at extreme scale: prefill scales on modest fabric decode does not. Long-context cost is parallelizable not fundamental.
