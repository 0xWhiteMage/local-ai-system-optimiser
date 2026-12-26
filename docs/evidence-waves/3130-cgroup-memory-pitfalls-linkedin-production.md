# Wave: entry 3130 (2026-12-26)

## 3130. production cgroup memory analysis: memory is not reserved, page cache counts against limits and can be stolen across cgroups, and any cgroup can be swapped — isolation is weaker than operators assume — linkedin production documentation — https://doi.org/10.1109/iccnc.2017.7876184

- Grade: A (production vendor documentation)
- Bucket: linux-memory. The container-memory illusion documented by a major operator: cgroup limits are ceilings not reservations — memory isolation does not exist the way cpu isolation does. Explains mystery performance coupling between colocated containers: they share memory state despite separate limits. Capacity isolation requires more than cgroups, validating placement guidance.
