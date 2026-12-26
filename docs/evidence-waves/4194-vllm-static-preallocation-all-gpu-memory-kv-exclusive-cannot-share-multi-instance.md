# Wave: entry 4194 (2026-12-26)

## 4194. vllm pre-allocates all gpu memory for kv page tables exclusively preventing use by activations or other instances: engine memory reservation is total and exclusive making multi-model colocation impossible — measurement — https://arxiv.org/abs/2407.15309

- Grade: A- (controlled measurement)
- Bucket: serving. The vllm memory exclusivity documented: kv page table allocation consumes all gpu memory making memory unavailable for any other purpose even when unused — engine memory is monopolized. Reservation is total. Sharing is impossible.
