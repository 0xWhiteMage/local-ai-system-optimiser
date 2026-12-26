# Wave: entry 3241 (2026-12-26)

## 3241. peer-reviewed concurrent serving comparison: vllm first token 0.5-3.5s versus ollama 54-122s — ollama hits a concurrency bottleneck near 10 users with 13-30 percent timeout errors — measurement — https://doi.org/10.3390/app16115435

- Grade: A- (peer-reviewed measurement)
- Bucket: engines. The engine-selection gap now in the peer-reviewed literature: the concurrency ceiling difference is not marginal but categorical — ollama degrades into error rates while vllm scales. Replicates the operator measurements at higher evidence grade. Engine choice remains the largest controllable serving variable for shared deployments.
