# Wave: entry 1567 (2026-12-24)

## 1567. cpu steal time misleads: quota-enforced waiting counts as steal even with no physical contention — metric semantics analysis — http://wpage.unina.it/stefano.rosiello/paper/rosiello_cpucontention_fgcs2019.pdf
- Grade: A- (peer-reviewed measurement analysis)
- Bucket: virtualization. Steal time doesn't mean theft: when a VM hits its own CPU quota, the enforced wait counts as steal time — even when physical CPUs are idle. Cloud users reading steal as evidence of noisy neighbors often misread their own quota enforcement. Metrics carry semantics that monitoring dashboards rarely explain: virtualization metrics need interpretation context.
