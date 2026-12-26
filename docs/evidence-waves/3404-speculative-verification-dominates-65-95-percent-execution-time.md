# Wave: entry 3404 (2026-12-26)

## 3404. verification by the target model takes 65-95 percent of execution time across all speculative decoding methods rising with model size and batch — measurement — https://www2.eecs.berkeley.edu/Pubs/TechRpts/2025/Archive/EECS-2025-224.pdf

- Grade: A- (peer-reviewed measurement)
- Bucket: speculation. The speculation cost structure documented: the draft is cheap but verification costs nearly a full forward pass — speedup exists only in the margin between them. Explains the batch-1-only finding mechanistically: verification cost scales with batch while draft benefit does not. The theoretical ceiling is set by verification not acceptance.
