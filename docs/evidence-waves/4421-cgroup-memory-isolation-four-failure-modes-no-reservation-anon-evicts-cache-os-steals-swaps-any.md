# Wave: entry 4421 (2026-12-26)

## 4421. cgroup memory isolation fails four ways with memory not reserved anonymous memory evicting page cache os stealing cache and os swapping any cgroup — analysis — https://doi.org/10.1109/iccnc.2017.7876184

- Grade: B+ (production analysis, LinkedIn)
- Bucket: linux-memory. The cgroup isolation gaps documented: memory limits are ceilings not reservations making container memory behavior unpredictable under pressure — cgroups leak. Isolation is partial. Ceilings not reserves.
