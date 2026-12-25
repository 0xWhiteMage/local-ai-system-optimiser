# Wave: entry 2552 (2026-12-25)

## 2552. llama cpp cross numa performance collapse mechanized: tensor buffers malloc allocated without numa awareness, barrier atomics cross node — arm vendor analysis with optimization — https://developer.arm.com/community/arm-community-blogs/b/ai-blog/posts/introduce-the-cross-numa-problem-and-optimization-in-llama-cpp-with-llama3-model-running-in-neoverse-n2
- Grade: A- (vendor engineering analysis)
- Bucket: hardware. The mechanism behind the numa-placement decode evidence: llama cpp allocates compute buffers with plain malloc — no first touch numa awareness — and its thread barrier uses cross node atomics. Performance drops specifically when threads exceed one numa node. Decode speed is memory placement, mechanized at the allocator level by the silicon vendor. Supports static numa binding and interleave guidance.
