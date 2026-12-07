# QA documentation: Digital Twin for Clothing

This folder holds the test documentation for the QA stage. The documents follow
the structure in ISO/IEC/IEEE 29119-3 (Test Documentation).

| Document | Purpose | Status |
|---|---|---|
| [test-plan.md](test-plan.md) | Scope, approach, environment, entry and exit criteria, risks | Draft 0.1 |
| [traceability-matrix.md](traceability-matrix.md) | Every feature, mapped to the dev team's requirement and test IDs and to the QA system tests, with results | 0.3 |
| [test-cases.md](test-cases.md) | System test cases (`QA-` IDs) with steps, expected results and results | 0.3 |
| [test-execution-log.md](test-execution-log.md) | Result and actual outcome of every test case and automated check (Run 1 on 3 Dec, Run 2 on 7 Dec: GPU worker) | 0.3 |
| [defect-log.md](defect-log.md) | Defects found, with links to their issues on the dev repository (#39 to #54) | 0.3 |
| [test-summary-report.md](test-summary-report.md) | Results and the go/no-go recommendation for production | 0.2 interim |
| `evidence/` | Screenshots, tool logs, `results.json`, and the browser scripts used | |

## Build under test

| Item | Value |
|---|---|
| Source | `Digital-Twin-Clothing/Digital-Twin-for-Clothing-dev`, branch `main` |
| Commit | `6a1d38d` (merge of dev PR 37, 3 Dec 2026) |
| Promoted to QA by | Pull request into this repository's `main` (planned for 8 Dec, after the DEF-01 fix). These documents were added on 7 Dec, ahead of the code. |

## ID scheme

- `F-nn`: a feature of the product, defined in the traceability matrix.
- `S1-UT-nn`, `S1-SEC-nn`, `S2-HT-nn`, `S2-GO-nn`, `S2-RT-nn`: the dev team's own unit test IDs (sprint 1 and 2). Kept unchanged.
- `FR-15` to `FR-22`: the dev team's functional requirement IDs found in `tryon-service/`.
- `QA-<area>-nn`: system test cases written by QA.
- `DEF-nn`: defects raised by QA.
