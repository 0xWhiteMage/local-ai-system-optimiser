# Wave: entry 2777 (2026-12-26)

## 2777. kv cache interleaving helps 19-76 percent at depth 8192 but hurts 11-20 percent at depth 128: the correct placement inverts with context depth — multi-node cpu decoding measurement — https://arxiv.org/abs/2610.28620

- Grade: A- (peer-reviewed measurement)
- Bucket: numa. The placement inversion quantified within a single engine: interleaving the kv cache across nodes is correct for long contexts and wrong for short ones — the same flag flips sign with workload depth. Autonuma balancing also moves 27-55 percent of the cache unpredictably during runs, making default placement unstable. Static numa guidance cannot be depth-universal even inside one workload family.
