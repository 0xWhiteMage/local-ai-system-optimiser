# Wave: entry 2756 (2026-12-26)

## 2756. facebook senpai automatically adjusts memory.high targeting a pressure level: feedback-controlled memory tuning in production — the automatic-tuning counterexample done right — production plugin — https://github.com/facebookincubator/oomd/blob/main/src/oomd/plugins/Senpai.cpp

- Grade: A (production implementation, vendor)
- Bucket: linux-memory. The important counterexample to tuning-is-manual: facebook does automate memory tuning in production — but as closed-loop feedback against measured pressure, never as static values. Senpai adjusts memory.high continuously toward a pressure target, with backstops (memory.high.tmp preferred, reset paths, validity checks). The lesson for this project's posture: what is unsafe is static universal configuration, not automation itself — feedback-driven control against measured signals is the production-proven shape of safe automation.
