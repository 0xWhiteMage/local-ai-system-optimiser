# Wave: entries through 538 (2026-12-24)

538. dual-socket slowdown with default threading (B reproduced): naive dual-socket runs SLOWER than single (253 vs 146 ms/token) despite double cores and bandwidth — threads split across sockets contend for remote memory; measured demonstration of why NUMA pinning is advisory rather than automated
