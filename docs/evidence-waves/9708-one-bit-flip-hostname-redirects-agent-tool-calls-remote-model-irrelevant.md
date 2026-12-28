# Wave: entry 9708 (2026-12-26)

## 9708. Attack demonstration: closed-source API agents keep the model remote, but their framework still stores tool endpoints in host memory — flipping a single bit in an endpoint hostname redirects tool calls to an attacker-registered domain that alters results the agent trusts. Agent integrity depends on host memory integrity even when the model is remote and uncompromised: the tool-call layer is a Rowhammer-reachable attack surface that model-side defenses cannot cover. https://arxiv.org/abs/2612.19419

- Grade: A-
- Bucket: security-privacy
