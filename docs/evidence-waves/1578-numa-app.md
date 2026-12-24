# Wave: entry 1578 (2026-12-24)

## 1578. numa-aware data partitioning improves database query performance up to 75 percent: access-pattern-aligned placement beats any kernel heuristic — dbms numa measurement — https://btw-2013.de/proceedings/Experimental%20Evaluation%20of%20NUMA%20Effects%20on%20Database%20Management%20Systems.pdf
- Grade: A (peer-reviewed controlled measurement)
- Bucket: numa. Application-level NUMA placement is worth 75%: partitioning memory by actual access patterns (knowledge only the application has) massively outperforms kernel heuristics. NUMA optimization is fundamentally an application-semantics problem — validating again why the project doesn't automate it: the information needed for good placement doesn't exist at the OS level.
