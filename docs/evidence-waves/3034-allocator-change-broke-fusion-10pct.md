# Wave: entry 3034 (2026-12-26)

## 3034. an allocator reuse change silently disabled kernel fusion costing 10 percent decode throughput: fusion code byte-identical but 300k extra kernel launches — gpu kernel time grew only 4 percent while launch overhead dominated — regression analysis — https://github.com/ggml-org/llama.cpp/issues/34369

- Grade: A- (upstream regression analysis)
- Bucket: measurement-methodology. The indirect-regression mechanism documented: performance-critical fusion depends on allocation layout, so memory-management changes break optimizations they never mention — kernel time barely moved while launch overhead dominated. Validates per-version measurement: regressions hide in component interactions invisible in the components themselves. Decode performance is fragile to innocent-looking changes.
