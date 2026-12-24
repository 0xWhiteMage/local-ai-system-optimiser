# Wave: entry 1513 (2026-12-24)

## 1513. kv eviction implementation bugs masquerade as method failures: a huggingface rope rotation flaw misaligned key cache positions and inflated token distances — implementation analysis — https://arxiv.org/pdf/2503.08879
- Grade: A- (peer-reviewed analysis with bug identification)
- Bucket: kv-cache. Evaluation results can be implementation artifacts: StreamLLM's poor long-context accuracy partially traced to a HuggingFace RoPE rotation flaw misaligning key-cache positions — correcting the bug substantially improved results. Published comparisons of systems embed framework bugs as if they were method properties. Replication with implementation scrutiny is required before believing negative results.
