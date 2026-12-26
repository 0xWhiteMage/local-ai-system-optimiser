# Wave: entry 3739 (2026-12-26)

## 3739. hypervisor ballooning to reclaim 9gb of vm memory additionally consumed 8gb of host memory: the reclamation mechanism has memory overhead approaching the reclaimed amount — measurement — http://article.nadiapub.com/IJGDC/vol7_no6/7.pdf

- Grade: C+ (reproducible measurement)
- Bucket: linux-memory. The ballooning-overhead measurement documented: guest kernel data structures scale with configured memory so ballooned-down vms still pay structural costs — reclamation is partial not complete. The balloon driver can also be uninstalled or unable to respond making the mechanism unreliable under exactly the pressure it exists for. Vm memory reclamation is lossy.
