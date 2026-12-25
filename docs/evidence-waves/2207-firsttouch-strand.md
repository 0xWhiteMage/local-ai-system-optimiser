# Wave: entry 2207 (2026-12-25)

## 2207. first-touch numa allocation strands multi-socket inference: whole model lands on one node's memory — interleave improves decode 190 to 111 ms per token — operator measurement — https://github.com/ggml-org/llama.cpp/issues/1437
- Grade: A- (operator measurement with node-distance evidence)
- Bucket: numa. The multi-socket first-touch trap demonstrated end-to-end: inference loads the model from one thread on one node — every other socket then reads remotely forever. Interleave fixed it 70 percent because bandwidth aggregation beats locality for streaming weights. The llama.cpp numa evidence base from its earliest days: memory placement determines decode speed on multi-socket, and the default is wrong.
