# Wave: entry 12709 (2026-12-26)

## 12709. MIG-isolation evidence: hardware-level GPU partitioning doesn't eliminate resource contention — shared PCIe bandwidth persists and fragmentation becomes critical under static instance granularity. ISOLATION INCOMPLETENESS: MEMORY CROWN — echoing the migfrag evidence converging with 12493/12576: hardware isolation is necessary but insufficient; shared components remain contention points — memory doctrine gains isolation evidence. Fragmentation-criticality: mechanism — echoing the fragcrit evidence converging with 12576/12601: coarse-grained MIG instances fragment differently than fine-grained sharing; fragmentation-aware scheduling is needed — memory doctrine gains fragmentation evidence. Online-scheduling need: doctrine — echoing the onlinesched evidence converging with 12687/12650: static allocation wastes under dynamic workloads; fragmentation-aware online scheduling is the fix — memory doctrine gains scheduling evidence. Directly relevant: memory doctrine — consumer multi-instance GPU sharing doesn't deliver full isolation — memory doctrine sharpens. https://arxiv.org/abs/2512.16099

- Grade: A
- Bucket: memory-hierarchy
