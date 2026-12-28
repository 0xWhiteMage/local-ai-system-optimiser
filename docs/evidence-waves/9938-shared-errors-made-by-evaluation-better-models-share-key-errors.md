# Wave: entry 9938 (2026-12-26)

## 9938. Controlled analysis of error-sharing across 91 models on MMLU and 144 trained reward models: much of what strong models get wrong together is made by the evaluation they share — wrong answer keys, teacher-label inheritance, and judge-favored error patterns. Because evaluation errors are systematic they survive scaling: the BETTER the models, the MORE of their shared errors belong to the key, and an average of judges is only as good as the mix on the panel. On 69 MMLU questions examined, the key itself disagrees with strong-model consensus. The remedy is outside evidence: check the key where strong models agree against it, collapse judges that vote alike into one joint vote, and apply blind recusal — which puts first the models that agree best with people on over nine in ten panels, while judge averages almost never do. Convergence of strong models is partly convergence on shared evaluation artifacts — error correlation is evidence about the benchmark, not just about the models. https://arxiv.org/abs/2612.02380

- Grade: A
- Bucket: measurement-validity
