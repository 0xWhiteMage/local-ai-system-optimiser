# Wave: entry 2271 (2026-12-25)

## 2271. first-touch placement is the variable not flags: same numa configuration decodes 16-19 tok/s when decode threads touch first, 12 when loader touches first — all flag variants identical otherwise — measured — https://inovello.dev/writeups/qwen3-flash-next-2x3090-expert-cache/
- Grade: A- (controlled single-operator measurement)
- Bucket: numa. The numa-for-inference mechanism nailed with unusual clarity: mmap pages land where they're first touched, and everything else is noise. Flags don't determine placement — touch order does. Explains irreproducibility of numa tuning across setups: the variable operators tune isn't the variable that matters. Directly validates the project's read-only numa posture: correct placement requires controlling execution order, not sysctl flags.
