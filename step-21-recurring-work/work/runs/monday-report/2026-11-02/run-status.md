# Run status: Monday report

**STARTED** 2026-12-22 11:49 UTC (real clock time of the run)
**FINISHED** 2026-12-22 11:54 UTC. **PROVISIONAL until Ben's `review.md` exists.**
**As-of date:** Monday 2 November 2026
**Payments file:** `copperleaf/payments-week-44.csv`
**Files read:** listed in `record.md`

## Checks

| Check | Result |
| --- | --- |
| As-of date is a Monday; run folder had no finished run | Pass |
| Payments dated in the week before (26 to 30 October) | Pass |
| Policy version | 4.0 |
| Payments in the file, each counted once | Pass: 42 |
| Matched plus unmatched equals file total | Pass: 29,450.15 + 1,917.76 = 31,367.91 |
| Invoices aged once each | Pass: 39 |
| Bands add to open total | Pass: 36,382.79 |
| Open total equals ledger open (65,832.94) less applied (29,450.15) | Pass |
| Against step 18 figures in the job sheet (36,382.79 open; 18,354.24 on 15 overdue) | Same |
| Overdue invoices not paid by any row in the payments file or `corrections.csv` | Pass (PAY-9041's payer is still unknown) |
| Comparison with the checked `figures.csv` | Not done: left for Ben |

## Not passed, or for a person

- Case-file row CF-11 disagrees with the KSoR headers (see `needs-a-person.md`).
- `work/inbox/payments-2026-11-03.csv` has no payment-check run.
- **Not committed or pushed:** this session could read and write files but had no way to run git on the computer that holds them.

## Files not read

`copperleaf/emails/`, `copperleaf/archive/credit-limits-2025.csv`, and policy v3.2 rules (Appendix A is part of the policy file and was not applied).
