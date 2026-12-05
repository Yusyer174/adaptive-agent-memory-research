# R4 interim contrast identifiability

This CPU-only audit supplements [#261](https://github.com/krapcys1-maker/adaptive-agent-memory-research/issues/261), using the V5B/V6 public packages at `98a48d21d9c80d985f66ad0453809f12375c0e74`. Its four source SHA-256 digests are in `tools/alfworld_cpu/r4_interim_identifiability.py`. It reads the published interim decision labels and evaluates how much those labels and the final rows identify about the earlier `retrieved_task − placebo` contrast. It leaves the scalar replication in #303 and the final stopped V5B look outside scope.

For each nonfinal, nonstopping look, an interim table is attainable from final rows if its gains, losses and ties are individually within the corresponding final counts and sum to the stage size. For gains G, losses L and n pairs, the mean is (G−L)/n and its protocol Wald variance is ((G+L)n−(G−L)²)/n³. The protocol uses 1/n for the standard error when variance is zero, design effect 1 and SESOI .12. The script applies the published label ordering and retains witnesses whose labels agree at both ends of the ±.00005 interval around the printed z. Tables compatible only at some hidden precision are therefore outside the robust counts.

| Look | Recorded label | Robust matching tables | Attainable paired means for the two witnesses |
| --- | --- | ---: | --- |
| V5B 1 | inconclusive | 722 | −17/103 and 31/103 |
| V6 1 | inconclusive | 1469 | −24/103 and 38/103 |
| V6 2 | positive | 858 | 9/201 and 50/201 |

These results show that each reported contrast label and the final paired margins alone are insufficient to recover its interim point estimate. Each table is feasible for that contrast at that look. Membership compatible with all arms, stage nesting, scheduling constraints and the exact joint decision history would need a separate analysis. A chronological completed-unit membership list for each stage, paired outcomes for those units, and full-precision decision parameters would support historical reconstruction.

From the repository root:

```sh
python3 -m unittest discover -s tests -p test_r4_interim_identifiability.py -v
python3 tools/alfworld_cpu/r4_interim_identifiability.py | diff -u data/contrib/r4-interim-identifiability/expected.json -
```

AI assistance (OpenAI Codex) was used to inspect the public packages and draft the script, tests and documentation. Maintainer review is pending. Repository licensing applies (Apache-2.0 for code, CC BY 4.0 for documentation/data).
