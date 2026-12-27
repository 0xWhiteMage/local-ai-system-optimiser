# Wave: entry 9570 (2026-12-26)

## 9570. Serverless memory-analysis: frameworks treat container memory requirements as additive, implicitly assuming no sharing, while the extensive commonality of runtimes, libraries, dependencies and application state across containers is already exploitable through existing operating-system memory-sharing mechanisms — memory footprint estimates built on the additive assumption overstate provisioning needs, and specialised memory-saving mechanisms add complexity for savings the OS already provides. Platform memory accounting must measure actual sharing before assuming worst-case addition. https://arxiv.org/abs/2612.37892

- Grade: B+
- Bucket: memory-hierarchy
