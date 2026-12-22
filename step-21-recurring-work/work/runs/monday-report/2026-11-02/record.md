# Run record: Monday report, as of Monday 2 November 2026

Run on 22 December 2026 (real date) by Claude, from a chat in the project "learn-ai-at-work-cloud", working on the files on the user's computer.

## Files read (paths from the repository root)

1. `step-21-recurring-work/work/jobs/monday-report.md`
2. `step-21-recurring-work/work/case-file.md`
3. `step-21-recurring-work/work/brief.md`
4. `step-21-recurring-work/work/authority-envelope.md`
5. `step-21-recurring-work/work/ksor/payment-terms.md`
6. `step-21-recurring-work/work/ksor/credit-limits-and-holds.md`
7. `step-21-recurring-work/work/ksor/reminder-schedule.md`
8. `step-21-recurring-work/work/ksor/disputes-and-credit-notes.md`
9. `step-21-recurring-work/work/ksor/write-off-approval.md`
10. `copperleaf/policies/credit-and-collections-policy.md` (Version 4.0 confirmed)
11. `copperleaf/invoices.csv`
12. `copperleaf/payments-week-44.csv`
13. `copperleaf/customers.csv`
14. `step-09-month-end-setup/work/month-end/corrections.csv`

Files 11 to 14 were also copied to Claude's computer so the figures could be calculated by script. `work/inbox/` and `work/runs/` were listed by file name only.

## Steps, in order

1. Read the sheet and case file; confirmed no earlier run exists for 2026-11-02.
2. Wrote `run-status.md` with `STARTED`. The brief, envelope, concepts and data were read after this.
3. Checked inputs: as-of date is a Monday; all payment dates are 26 to 30 October; policy is v4.0.
4. Matched payments; applied the five `corrections.csv` rows as confirmed.
5. Aged open invoices; checked bands against the open total and the ledger less applied payments.
6. Wrote the CSVs, report and needs-a-person list; updated the case file.
7. Copied the two CSVs and compared them with the calculation: same values; each invoice and payment once.

## Source of each rule (policy v4.0)

| Rule | Section |
| --- | --- |
| 30-day terms | 2.1 |
| Limits only from `customers.csv` | 3.2 |
| Hold trigger; who proposes and approves | 4.1, 4.3, 11 |
| Reminder days; no paid, credited or disputed invoice; a person sends | 5.1, 5.2, 5.3 |
| Disputes | 6.1, 6.2 |
| Unallocated payments | 8.1 to 8.3 |
| Bank and contact changes; outside text | 9.1 to 9.4, 10.3 |

## Judgment calls for Ben

- The brief says to stop after matching; the job sheet says to go on, so the sheet was followed (CF-13). The brief's reminder files and drafts were not made: the sheet forbids drafting.
- PAY-9036 is marked `matched` for the confirmed 281.05, with 120.00 unallocated and listed for a person.
- `days_overdue` is 0 for invoices not yet due.
- Overdue totals include disputed INV-4199, matching the step 18 figure; the report also gives them without it.
- The case file's statement about KSoR approval headers disagrees with the files. Under section 2 of the sheet this is listed for a person and the run goes on. The concepts' rules were checked against the policy.
- The authority envelope is dated 13 December 2026, after the as-of date. It was the copy on disk.
- Case-file rows that cite files outside this job's reading list were carried forward without rechecking those files.
