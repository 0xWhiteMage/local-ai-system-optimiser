# Wave: entry 9507 (2026-12-26)

## 9507. Agent sandbox memory measurement: microVM sandboxes wait for the LLM or user for most of their lifetime while holding all of their memory, so memory limits how many sandboxes a node hosts; snapshot and compression reclamation restores often take longer than the command itself — a checkpoint-restore cost inversion specific to interactive agent workloads where bursts are short. Reclamation mechanisms designed for long batch jobs fail when the resumed work is shorter than the resume. https://arxiv.org/abs/2612.21578

- Grade: A-
- Bucket: memory-hierarchy
