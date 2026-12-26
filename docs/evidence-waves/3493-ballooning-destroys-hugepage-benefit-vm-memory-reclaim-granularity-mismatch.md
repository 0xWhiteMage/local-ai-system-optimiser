# Wave: entry 3493 (2026-12-26)

## 3493. an application that benefits from hugepages loses its performance advantage when the guest os experiences memory ballooning because kvm reclaims memory at base-page granularity — measurement — https://doi.org/10.1145/3240302.3240420

- Grade: A- (peer-reviewed measurement)
- Bucket: virtualization. The ballooning-hugepage conflict documented: dynamic memory management shatters hugepage-backed regions from underneath the guest — vm memory optimization and hugepage optimization are structurally incompatible in current kvm. Cloud inference with hugepages loses the benefit exactly when the host needs memory back.
