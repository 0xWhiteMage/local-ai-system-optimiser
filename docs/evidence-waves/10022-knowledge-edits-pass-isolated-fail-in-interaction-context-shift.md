# Wave: entry 10022 (2026-12-26)

## 10022. Multi-agent knowledge-editing evaluation across two LLM families and three multi-agent architectures: edits that succeed on clean isolated prompts FAIL during interaction — the mechanism is interaction-induced representation shift, where role instructions and peer messages change the internal representation used to retrieve the edited fact, weakening standard editors. Large drops appear from isolated edit success to final system success; editing every agent scales cost with the number of roles, while distributionally robust single-agent editing with deployment-relevant conflicting contexts recovers system-level behavior. Knowledge editing validated in isolation measures a property the deployment context destroys: the edit targets a retrieval key, and multi-agent interaction moves the key. Correctness maintenance in composed systems requires editing against deployment-context distributions, not benchmark prompts — the same lesson as the state-dependent safety evidence: composition changes what the component-level measurement means. https://arxiv.org/abs/2612.40208

- Grade: A-
- Bucket: correctness-validation
