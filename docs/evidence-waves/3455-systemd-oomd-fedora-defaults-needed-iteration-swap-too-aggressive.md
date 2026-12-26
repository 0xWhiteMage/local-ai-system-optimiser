# Wave: entry 3455 (2026-12-26)

## 3455. fedora deployment of psi-based oom killing required correcting initial limits that were too low swap killing that was too aggressive and high cpu overhead: even vendor-shipped pressure management needed field iteration — production experience — https://lpc.events/event/11/contributions/900/attachments/764/1642/%5BLPC%202021%5D%20systemd-oomd_%20PSI-based%20OOM%20kills%20in%20systemd.pdf

- Grade: B+ (vendor production experience)
- Bucket: linux-memory. The psi-killer calibration difficulty documented: thresholds that worked at facebook failed as distro defaults — pressure limits are environment-shaped even for read-only signals. Confirms memory management automation requires local validation. Validates detection-over-automation: reporting pressure is safe where acting on it is not.
