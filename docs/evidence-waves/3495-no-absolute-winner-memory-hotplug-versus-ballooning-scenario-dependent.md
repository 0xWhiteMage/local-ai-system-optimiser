# Wave: entry 3495 (2026-12-26)

## 3495. quantitative comparison shows there is no absolute winner between memory hotplug and ballooning across scenarios: dynamic memory allocation technique choice is deployment-dependent — measurement — https://www.comp.nus.edu.sg/~hebs/pub/Hotplug-tpds.pdf

- Grade: A- (peer-reviewed measurement)
- Bucket: virtualization. The vm memory-management no-universal-answer documented: even the mechanism for dynamic memory resizing is workload-dependent — hotplug wins on granularity and persistence ballooning on speed and simplicity. Extends the pattern to hypervisor memory machinery: the resize primitive itself must be chosen per scenario.
