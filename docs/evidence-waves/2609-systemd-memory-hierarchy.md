# Wave: entry 2609 (2026-12-25)

## 2609. systemd graded memory protection hierarchy: memorymin protected within ancestors, memorylow best effort, memoryhigh throttle, memorymax wall — vendor documentation — https://www.freedesktop.org/software/systemd/man/latest/systemd.resource-control.html
- Grade: A- (vendor documentation)
- Bucket: containers. The complete systemd memory control map: protection is hierarchical — memorymin only protects within what ancestors protect. Service memory configuration interacts with slice hierarchy. Inference server deployment guidance: memory protection configuration belongs in systemd units and its semantics are ancestor dependent.
