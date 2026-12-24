# Wave: entry 1570 (2026-12-24)

## 1570. nested virtualization amplifies host-load sensitivity catastrophically: compilation benchmarks stretch 9 minutes to 7 hours under full host load — nesting measurement — https://aaltodoc.aalto.fi/bitstream/123456789/27890/2/master_Kuutvuori_Jani_2017.pdf
- Grade: B+ (controlled measurement)
- Bucket: virtualization. Virtualization layering multiplies interference: nested environments show 45x slowdowns under host load where bare virtualization shows modest degradation. Each virtualization layer adds a scheduling queue between work and hardware. Cloud inference in nested containers-on-VMs inherits compounding queueing: interference effects multiply, not add.
