# Wave: entry 1548 (2026-12-24)

## 1548. fork encourages memory overcommit structurally: copy-on-write accounting forces the choice between fork failures and heuristic oom killing — hotos analysis — https://web.eecs.umich.edu/~ryanph/jhu/cs318/fall22/readings/fork-hotos19.pdf
- Grade: A (peer-reviewed systems analysis)
- Bucket: memory-management. Why overcommit exists: fork's copy-on-write creates potential allocations the kernel can't accurately account — conservative accounting breaks fork-exec patterns, so Linux overcommits and accepts the heuristic OOM killer as the consequence. The OOM killer's existence is downstream of fork's design: process-model decisions shape memory-failure semantics decades later.
