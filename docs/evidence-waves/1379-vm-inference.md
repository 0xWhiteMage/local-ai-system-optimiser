# Wave: entry 1379 (2026-12-24)

## 1379. virtualization inference overhead small but topology-sensitive: full logical-cpu deployment beats oversubscription 26.6 percent; multiple smaller vms edge one big vm — vmware openvino measurement — https://blogs.vmware.com/cloud-foundation/2020/12/07/max-dl-inference-performance-vmware-vsphere-intel-arch-openvino/
- Grade: B+ (vendor-controlled measurement)
- Bucket: virtualization. Virtualized inference economics measured: hyperthreaded full-CPU VMs beat oversubscribed configurations by 26.6%, and multiple smaller VMs slightly edge one big VM for multi-application deployment. Virtualization itself is cheap for CPU inference when topology-aligned; the costs appear in oversubscription and NUMA misalignment, not the hypervisor layer per se — refining the KVM-cost evidence thread.
