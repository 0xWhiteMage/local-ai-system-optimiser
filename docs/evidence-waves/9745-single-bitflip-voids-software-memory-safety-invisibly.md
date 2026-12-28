# Wave: entry 9745 (2026-12-26)

## 9745. Attack demonstration against Fil-C software-capability memory safety: the runtime guarantee rests on an unstated hardware assumption that DRAM preserves capabilities, and Rowhammer breaks it — a single 0-to-1 bit flip in a capability upper-bound word expands the pointer permitted range by 2^k bytes completely invisibly to the runtime, raising no panic or signal, converting existing Rowhammer attacks into secret disclosure and privilege escalation across four victim case studies. Software memory-safety enforcement is only as strong as the bit integrity of the metadata it checks: safety properties certified in software evaporate silently under hardware fault models the runtime cannot observe. https://arxiv.org/abs/2610.33748

- Grade: A
- Bucket: security-privacy
