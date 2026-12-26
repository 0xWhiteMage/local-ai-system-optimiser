# Wave: entry 3375 (2026-12-26)

## 3375. virtio-balloon performance impact is almost completely caused by the hypervisor discarding pages one madvise per 4k page: hugepage ballooning is 143x faster — measurement — https://doi.org/10.1145/3689031.3717484

- Grade: A- (peer-reviewed measurement)
- Bucket: virtualization. The ballooning-cost attribution documented: the memory reclaim mechanism transfers cost to per-page hypervisor operations — small pages multiply the tax orders of magnitude. Vm memory resizing is not free capacity management: each transition burns time proportional to page count. Replicates the granularity-costs pattern at the virtualization layer.
