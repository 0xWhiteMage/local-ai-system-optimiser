# Wave: entry 3119 (2026-12-26)

## 3119. the kernel vendor documents attack-vector controls encouraging administrators to disable irrelevant mitigations to recoup performance: mitigation configuration is a vendor-sanctioned per-deployment decision — vendor documentation — https://www.kernel.org/dochtml/latest/admin-guide/hw-vuln/attack_vector_controls.html

- Grade: A (vendor documentation)
- Bucket: kernel. The vendor-sanctioned mitigation-tuning path documented: the kernel itself says administrators should assess which attack vectors apply and disable the rest — single-user inference boxes have a different threat model than multi-tenant hosts. The performance cost of mitigations is partly a configuration choice the vendor explicitly supports. Relevant to posture: security configuration is workload-shaped even by the vendor account.
