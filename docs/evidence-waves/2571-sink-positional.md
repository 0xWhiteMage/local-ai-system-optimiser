# Wave: entry 2571 (2026-12-25)

## 2571. attention sink importance is positional not semantic: replacing first tokens with newlines preserves the effect — models learn bias toward absolute position — iclr analysis — https://arxiv.org/html/2309.17453v4
- Grade: A (peer-reviewed analysis)
- Bucket: inference-architecture. The mechanism of the sink: position, not content — the model dumps excess attention on the first positions as a softmax normalization artifact. Eviction policies can exploit this mechanically — sink tokens need not carry meaning. Validates streaming architectures that pin initial kv cache entries while windowing the rest.
