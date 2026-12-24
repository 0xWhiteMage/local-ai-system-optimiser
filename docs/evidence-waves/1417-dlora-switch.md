# Wave: entry 1417 (2026-12-24)

## 1417. merged versus unmerged adapter inference is workload-skew-dependent: dynamic switching beats either static choice by 2.4-5.2x — dlora measurement — https://www.usenix.org/system/files/osdi24-wu-bingyang.pdf
- Grade: A (peer-reviewed)
- Bucket: serving. Even the adapter-inference mode is workload-dependent: merged inference wins under high skew (few dominant adapters) but loses under diverse load, unmerged vice versa — and dynamic workload-aware switching beats both static choices by 2.4-5.2x. Yet another instance of the master pattern: static configurations are wrong somewhere always.
