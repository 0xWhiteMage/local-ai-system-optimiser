# Wave: entry 3410 (2026-12-26)

## 3410. per-token constraint mask generation spans 36 microseconds to 427 milliseconds across engines for identical semantics: a 10000x implementation spread on the same task — measurement — https://proceedings.mlsys.org/paper_files/paper/2025/file/5c20ca4b0b20b0bd2f1d839dc605e70f-Paper-Conference.pdf

- Grade: A (peer-reviewed measurement)
- Bucket: serving. The constrained-decoding cost spread quantified at the extreme: xgrammar 36us versus outlines 427ms on python grammars — engine choice determines whether structure costs nothing or dominates generation. For token rates decode-shaped this means grammar can cost more than inference itself. Another engine-owned variable larger than any system tuning.
