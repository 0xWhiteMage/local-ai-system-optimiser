# Wave: entry 5612 (2026-12-26)

## 5612. nccl three protocols trade latency against bandwidth exactly — ll 1us at 50 percent bandwidth ll128 2us at 95 percent simple 6us at 100 percent — plus fixed 5us launch overhead making small collectives latency dominated — vendor documentation — https://github.com/NVIDIA/nccl-tests/issues/123

- Grade: A (vendor documentation)
- Bucket: distributed-evidence. The collective latency structure: small collectives pay fixed latency regardless of bandwidth making synchronization frequency not transport the scaling constraint — vendor documented.
