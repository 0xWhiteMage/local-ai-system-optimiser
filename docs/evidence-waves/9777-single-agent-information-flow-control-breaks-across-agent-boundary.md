# Wave: entry 9777 (2026-12-26)

## 9777. Security analysis of architecture-level prompt-injection defences: information-flow control that blocks an attack within a single agent fails across two agents because data loses its untrusted label as it passes between them — the same payload FIDES blocks internally succeeds end-to-end in multi-agent propagation; the conservative fix of treating all inter-agent messages as untrusted blocks the attack at the cost of severely limiting legitimate collaboration. Security labels are not compositional across agent boundaries: trust metadata is a per-agent-local property that evaporates at every handoff, so multi-agent systems built from individually-secure agents are insecure in composition. Any agent-security architecture must either propagate taint globally or accept the infection surface — there is no local fix. https://arxiv.org/abs/2612.37946

- Grade: A
- Bucket: security-privacy
