# Wave: entry 2265 (2026-12-25)

## 2265. sub-linear-memory methods fail in multi-turn scenarios: kv reuse across turns exposes compression that single-request evaluation hides — scbench — https://proceedings.iclr.cc/paper_files/paper/2025/file/a540b17fb2295c736d5afd6c507acf66-Paper-Conference.pdf
- Grade: A (peer-reviewed)
- Bucket: serving-config. The evaluation-methodology gap in kv compression: single-request benchmarks miss the multi-turn lifecycle where compression losses compound. Real usage involves cache reuse across turns — evaluating compression on isolated requests systematically overstates quality. Another measurement-methodology warning: benchmark shape determines verdicts.
