# Wave: entry 2293 (2026-12-25)

## 2293. gpu task-switching overhead 5.8-7.6 seconds decomposed: cleaning, initialization, memory allocation, model transfer all substantial — osdi measurement — https://files.usenix.org/s3fs-public/cdn/osdi20-bai.pdf
- Grade: A (peer-reviewed)
- Bucket: nvidia. The context-switch cost anatomy on gpu: every phase of task transition is expensive — initialization alone is seconds. Explains why gpu sharing mechanisms all involve tradeoffs: the switching cost is structural and multi-component. Keeping one model resident avoids the entire cost class — the utilization-versus-switching tension quantified.
