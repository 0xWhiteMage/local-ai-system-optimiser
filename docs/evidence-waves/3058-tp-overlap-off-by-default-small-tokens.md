# Wave: entry 3058 (2026-12-26)

## 3058. tensor-parallel communication costs 20 percent even over nvlink and overlap techniques are off by default because low-latency serving uses too few tokens per iteration for decomposition to pay — mlsys measurement — https://proceedings.mlsys.org/paper_files/paper/2026/file/73ba81c7b25134a559c8a9c39ec1a4c3-Paper-Conference.pdf

- Grade: A (peer-reviewed measurement)
- Bucket: tensor-parallel. The overlap paradox documented: the fix for communication overhead exists but is disabled exactly where the overhead matters most — small-batch low-latency serving cannot afford the decomposition the overlap requires. Communication in tp decode is a structural cost at serving latency targets, not an implementation accident. Validates multi-gpu decode carrying irreducible overhead for interactive use.
