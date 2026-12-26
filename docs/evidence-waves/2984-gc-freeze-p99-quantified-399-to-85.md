# Wave: entry 2984 (2026-12-26)

## 2984. gc freeze after warmup cuts streaming gap p99 from 399.58 to 84.82ms in production a/b: generation-2 pauses of 325ms were collecting zero objects — upstream measurement — https://github.com/ai-dynamo/dynamo/pull/15203

- Grade: A- (upstream production a/b)
- Bucket: serving. The gc-freeze magnitude quantified with clean a/b: pure waste elimination — pauses scanning millions of immortal objects for nothing. Validates warmup-then-freeze as a serving deployment step and replicates the python-runtime-cost evidence at production scale. Inference serving inherits the host language runtime's pathologies — engine configuration must manage them.
