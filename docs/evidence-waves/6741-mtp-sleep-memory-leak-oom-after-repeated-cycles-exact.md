# Wave: entry 6741 (2026-12-26)

## 6741. documented bug finding gpu memory remaining allocated during sleep with multi token prediction causing out of memory after repeated sleep resume cycles making sleep mode unreliable with speculation enabled — documented bug fixed may 2026 — https://retrivium.ai/journal/llama-server-sleep-draft-mtp-resource-cleanup-may2026-fix/

- Grade: B (documented bug)
- Bucket: memory evidence: sleep mode leaked gpu memory with speculative decoding causing oom after repeated cycles making feature interactions a resource hazard — memory evidence.
