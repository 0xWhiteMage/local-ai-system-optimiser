# Wave: entry 2722 (2026-12-26)

## 2722. mglru production regression mechanism: cold anonymous pages shielded by aging gate forcing hot file eviction first — swappiness bypassed entirely — 1gb less memavailable at 16gb — sigops production measurement — https://dl.acm.org/doi/10.1145/3828523.3857058

- Grade: A (peer-reviewed production measurement)
- Bucket: linux-memory. The swappiness-bypass mechanism nailed at production scale: mglru's generational aging means anonymous pages must age through multiple generations before reclaimable, while file pages are reclaimed immediately — so the canonical anon-versus-file balance parameter is structurally bypassed. Tuning swappiness on an mglru kernel adjusts a knob disconnected from the mechanism. The measured cost: roughly 1gb less memavailable on a 16gb device — the aging gate, not the balance weight, decides what gets reclaimed. Validates the read-only swappiness posture: the parameter's semantics are implementation-defined per kernel generation.
