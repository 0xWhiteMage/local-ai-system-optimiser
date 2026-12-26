# Wave: entry 3121 (2026-12-26)

## 3121. optimal reasoning length varies across problem difficulty: uniform compute allocation is suboptimal and stopping at moderate budgets maintains accuracy at large cost reduction — measurement — https://aclanthology.org/2026.findings-acl.1199/

- Grade: A- (peer-reviewed measurement)
- Bucket: serving. The adaptive-compute economics documented: fixed thinking budgets waste compute on easy problems and underserve hard ones — the correct budget is per-request, which the serving layer cannot know in advance. Another replication of the output-length uncertainty problem: inference cost per request is intrinsically unpredictable because the right amount of compute is content-dependent.
