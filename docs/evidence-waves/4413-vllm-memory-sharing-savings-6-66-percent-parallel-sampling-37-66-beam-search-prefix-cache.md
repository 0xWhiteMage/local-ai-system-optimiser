# Wave: entry 4413 (2026-12-26)

## 4413. memory sharing saves 6-30 percent on parallel sampling and 37-66 percent on beam search through prefix cache sharing in pagedattention — measurement — https://arxiv.org/pdf/2309.06180.pdf

- Grade: A (peer-reviewed, SOSP)
- Bucket: serving. The sharing savings quantified: prefix sharing recovers a third to two-thirds of memory in beam search making sharing the second-largest memory optimization after paging — sharing saves up to 66 percent. Beam search benefits most. Sharing is capacity.
