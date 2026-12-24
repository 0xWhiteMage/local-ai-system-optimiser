# Wave: entry 1551 (2026-12-24)

## 1551. output length ranks are predictable even when exact lengths are not: learning-to-rank approximates shortest-job-first yielding 2.8x lower chatbot latency — neurips scheduler evaluation — https://proceedings.neurips.cc/paper_files/paper/2024/file/6c8985579293e0209bdaa4f21bb1d237-Paper-Conference.pdf
- Grade: A (peer-reviewed, production-system integration)
- Bucket: serving-scheduling. The memoryless-output tension resolved: exact output length is unpredictable (memoryless exponential per entry 1455) but the RANK ordering of a batch is learnable — relative length prediction enables approximate shortest-job-first with 2.8x latency reduction. Scheduling gains come from distributional ordering not point prediction. HOL blocking in FCFS serving is a fixable design choice, not inherent.
