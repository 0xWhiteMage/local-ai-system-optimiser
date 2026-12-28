# Wave: entry 9891 (2026-12-26)

## 9891. FaaSpot serverless-workflow analysis: a preemption at a fan-out node or a task feeding a fan-in node stalls every parallel branch, cascading a single preemption into a workflow-wide failure — but cascade-prone positions are determined by the DAG topology and can be identified BEFORE execution, enabling all-spot execution with no on-demand fallback. Failure impact in distributed workflows is a structural property, not a uniform risk: the same failure probability is catastrophic at topology-critical positions and cheap elsewhere, so uniform reliability investment misallocates protection. Risk assessment that ignores graph structure treats all tasks as equivalent when their blast radii differ by orders of magnitude. Topology-aware placement converts an economics problem (spot versus on-demand) into a graph problem — the expensive guarantee is only needed where the topology makes failure cascade. https://arxiv.org/abs/2610.26709

- Grade: A-
- Bucket: measurement-validity
