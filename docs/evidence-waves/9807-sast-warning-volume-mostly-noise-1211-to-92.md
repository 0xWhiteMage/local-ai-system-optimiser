# Wave: entry 9807 (2026-12-26)

## 9807. TriGuard semantic-triangulation study: on 11 real C/C++ projects, 1,211 Infer warnings reduce to 92 true positives and 259 Cppcheck warnings to 50 — over 90% of static-analysis warning volume is noise, and stock CodeQL precision is only 72.71% on the OWASP benchmark, meaning more than a quarter of confirmed warnings are false. Raw SAST warning counts measure rule design flaws, not vulnerability density: security posture inferred from scanner output volume is largely an artefact of tool noise. The same analysis surfaced a previously-unknown heap out-of-bounds read the noise had hidden — real vulnerabilities hide inside warning floods. Any security gate keyed on raw warning count optimises noise suppression, not safety. https://arxiv.org/abs/2612.40696

- Grade: A-
- Bucket: security-privacy
