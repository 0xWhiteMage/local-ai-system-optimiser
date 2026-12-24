# Wave: entry 1621 (2026-12-24)

## 1621. speculative decoding is net-harmful in the worst domain: acceptance spans 0.21-0.79 and speedup 0.97-2.13x across five domains — a 16-prompt offline probe predicts the deployment decision — acceptance characterization — https://doi.org/10.1109/incect72370.2026.11742789
- Grade: A- (systematic measurement)
- Bucket: serving-engines. Speculative decoding's published speedups do not transfer across input domains: acceptance is a property of the generated continuation, not the prompt, and the worst domain falls below 1.0x — actively harmful. The good news for operators: a 37-second offline probe predicts the correct enable decision per domain. Yet another engine-level operating-point function — validates keeping speculative decoding strictly advisory.
