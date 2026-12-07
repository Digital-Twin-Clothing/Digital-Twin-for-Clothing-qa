# Test summary report (interim)

| Field | Value |
|---|---|
| Report ID | TSR-QA-01, version 0.2 (interim: DEF-01 re-test still to run) |
| Test plan | TP-QA-01 |
| Build tested | dev `main` at `6a1d38d` |
| Test period | 3 Dec 2026 (Run 1) and 7 Dec 2026 (Run 2, GPU worker) |
| Prepared by | Basanta (QA) |

## 1. Summary

The build was tested on an isolated test machine with the app's built-in local
stand-ins for the database, file storage and email (no cloud, no GPU) on 3 Dec (Run 1).
The avatar worker was tested on a Google Colab T4 GPU on 7 Dec (Run 2). Together they ran:
- all automated checks except the Docker image builds;
- 50 of the 51 system test cases (the other one is not applicable to this build).

Accounts, access control, photo upload, the shop, size recommendation, the bag,
privacy between users and the GPU avatar worker all work as expected. The worker built a
3D body from four photos in 15 to 18 seconds on a T4 GPU and rejected every invalid request.

Two test cases failed:
- **Deleting an account leaves the user's body measurements in the database** (DEF-01, High).
- **After sign-in, users are not returned to the page they asked for** (DEF-14, Low).

The browser view of 3D try-on (QA-TRY-01 to 04) is still Partial: it needs the website
connected to a running GPU worker. The try-on engine behind it passed.

## 2. Results

| Priority | Planned | Pass | Partial | Fail | Not run | Not applicable |
|---|---|---|---|---|---|---|
| High | 32 | 29 | 1 | 2 | 0 | 0 |
| Medium | 14 | 11 | 3 | 0 | 0 | 0 |
| Low | 5 | 4 | 0 | 0 | 0 | 1 |
| **Total** | **51** | **44** | **4** | **2** | **0** | **1** |

Details for every case: [test-execution-log.md](test-execution-log.md).

**Automated checks on the build:**

| Check | Result |
|---|---|
| Typecheck | Pass |
| Unit tests (Vitest) | Pass: 185 of 185 |
| ML1 worker tests (pytest, Python 3.11) | Pass: 20 passed, 1 skipped |
| Try-on service tests (pytest, Python 3.11) | Pass: 4 of 4 |
| Production build (`next build`) | Pass, 2 warnings (DEF-16) |
| Docker image builds | Not run (test machine blocked by Docker Hub rate limit); built by dev's pipeline on deploy |

## 3. Defects

| Severity | Found | Confirmed by test | Confirmed in code | Suspected | Fixed |
|---|---|---|---|---|---|
| Critical | 0 | 0 | 0 | 0 | 0 |
| High | 1 | 1 (DEF-01) | 0 | 0 | 0 |
| Medium | 4 | 1 (DEF-15) | 1 (DEF-03) | 2 (DEF-02, DEF-04) | 0 |
| Low | 11 | 3 (DEF-09, 14, 16) | 8 | 0 | 0 |
| **Total** | **16** | **5** | **9** | **2** | **0** |

All 16 are described in [defect-log.md](defect-log.md). They were filed as issues #39 to #54
on the dev repository on 7 Dec 2026, labelled `qa` and by severity. The fix for DEF-01 was
requested from the developers the same day.

## 4. Deviations from the test plan

1. **Environment:** the tests ran on an isolated Linux test machine with a scripted Chromium browser, instead of a laptop or Cloud Shell. Same local stand-ins as planned.
2. **Measurements form hidden:** QA-PRF-01 and 02 ran against the API; QA-PRF-03 is not applicable (see DEF-15).
3. **Try-on:** the browser pages need a GPU-built body, so QA-TRY-01 to 04 tested the try-on engine through the app's API with the preset avatars ("Partial").
4. **Not run:** Docker image builds (environment limit) and Google sign-in (F-03).
5. **Test data (Run 1):** synthetic photos (drawn figures), not real people. These are enough for upload, validation and privacy tests, but not for checking avatar accuracy.
6. **GPU worker on Colab (Run 2):** the worker ran on a free Google Colab T4 GPU instead of the team's cloud GPU, with the same code, pinned libraries and model files. Colab's `MPLBACKEND` setting stopped the worker at its first start; it was restarted with `MPLBACKEND=Agg`. This was a test-environment issue, not a product defect.

## 5. Exit criteria

| Criterion | Met? |
|---|---|
| All High priority cases executed, and at least 90% of all cases | **Yes.** 32 of 32 High cases executed, and 50 of 51 (98%) overall; the other one is not applicable. |
| No open Critical or High defects without an agreed decision | **No.** DEF-01 (High) is open. |
| Traceability matrix complete | Yes, with results for all 19 features |
| Report reviewed by the team | Not yet |

## 6. Recommendation

**No-go for production for now.**

Testing can be closed and a **Go** given when:
1. DEF-01 is fixed in dev, promoted to QA, and QA-PRV-03 passes on re-test;
2. the browser view of QA-TRY-01 to 04 is checked with the GPU worker, or the team records a decision to release with it Partial;
3. the team decides on DEF-15 (bring the measurements form back, or remove the prompts) and DEF-14.

QA-ML-01 to 05, the earlier condition 2, passed on 7 Dec.

The remaining Low defects can be fixed later, or accepted and recorded.

## 7. Approvals

| Name | Role | Date |
|---|---|---|
| | QA lead | |
| | Team lead | |
