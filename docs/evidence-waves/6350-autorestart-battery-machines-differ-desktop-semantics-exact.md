# Wave: entry 6350 (2026-12-26)

## 6350. operational testing finds macbooks do not power on after ac restore because battery presence changes autorestart semantics making the power recovery feature desktop specific and requiring per machine capability detection — operational measurement — https://blog.cashwu.com/blog/2026/macbook-pro-remote-power-on

- Grade: B (reproducible operational)
- Bucket: mac-evidence. Macheadless scoping evidence: autorestart is desktop only in practice so detection must distinguish battery machines making capability detection a correctness requirement — mac power evidence.
