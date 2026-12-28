# Wave: entry 10167 (2026-12-26)

## 10167. Offline feasibility study on a real 26,000-document customer-support corpus: GraphRAG-style triplet extraction gains are available WITHOUT a graph database — storing triplets as a second index in the same standard text-search engine retrieved by the same hybrid pipeline. The deciding variable is delivery form: inlining identical verbalized triplets into document bodies LOWERS retrieval below the text-only baseline, while indexing them separately raises recall-at-10 by +9.1 percentage points on a 762-query gold set. Under token-matched control the second index gains on four of five corpora and LOSES on ESCI by 0.69pp — what determines the gain size is unknown. Answer accuracy rises +4.6pp average at +0.3-0.9 percent retrieval latency. The same content helps or hurts depending on where it is indexed: augmentation-form is a sign-determining decision, not an implementation detail. The production-relevant result: no new database infrastructure is needed — but naive integration actively harms retrieval. https://arxiv.org/abs/2612.40121

- Grade: A
- Bucket: memory-hierarchy
