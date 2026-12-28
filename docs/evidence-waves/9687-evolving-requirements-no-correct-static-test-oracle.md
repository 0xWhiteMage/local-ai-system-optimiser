# Wave: entry 9687 (2026-12-26)

## 9687. Benchmark construction analysis across 529 sequential user requests on 65 projects: under evolving requirements, testing only the latest request misses broken features, but reusing every earlier test penalizes changes the user deliberately requested — the correct test suite is a function of the request history, not the codebase. There is no static oracle for regression testing under requirement churn: pass/fail outcomes depend on which requests remain active, so evaluating agents on fixed test suites measures neither regression control nor instruction-following when users revise what they want. https://arxiv.org/abs/2612.41291

- Grade: A-
- Bucket: measurement-validity
