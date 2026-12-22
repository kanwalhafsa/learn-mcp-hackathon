# Needs a person, as of Monday 2 November 2026

**PROVISIONAL until Ben has checked `payment-matches.csv`.** Nothing here has been acted on.
"Not set" means no source gives a deadline. Rosa reads this list by 17:00 on 2 November (job sheet section 6).

## Payments (8.1)

| Item | Amount | Reason and rows used | Policy | Who decides | By when |
| --- | ---: | --- | --- | --- | --- |
| CF-01: PAY-9039, Sunny Side Diner (C022) | 792.45 | Duplicate of PAY-9001 (same payer, amount, INV-4215); PAY-9001 applied | 8.1, 8.2 | Ben; Rosa for any refund (8.3) | Not set (start of the 5 working days unconfirmed) |
| CF-02: PAY-9040, Quarry Lane Café (C014) | 152.91 | INV-4122 already paid 152.91 of 152.91 | 8.1, 8.2 | Ben | Not set (as above) |
| CF-03: PAY-9041, KESTREL EVENTS LTD | 640.00 | Payer not in `customers.csv`; "KESTREL 2211" is not an invoice | 8.1, 8.2 | Ben | Not set (as above) |
| CF-04: PAY-9042, Little Fern Café (C002) | 212.40 | INV-9999 is not in `invoices.csv` | 8.1, 8.2 | Ben | Not set (as above) |
| CF-05: PAY-9036 excess, Station Square Kiosks (C018) | 120.00 | Paid 401.05; 281.05 applied to INV-4242 (`corrections.csv`, Rosa) | 8.1 to 8.3, 11 | Ben proposes, Rosa decides any refund | Not set (as above) |

## Holds

| Item | Amount | Reason | Policy | Who decides | By when |
| --- | ---: | --- | --- | --- | --- |
| CF-07: hold proposal, Harbourline Hotels Group (C001) | 1,414.76 (balance 10,211.79) | INV-4141 is 72 days overdue. Not placed. Limit 25,000, so the Owner is told | 4.1, 4.3 | Ben proposes, Rosa approves | Rosa reads 2 Nov 17:00; Owner told the day of approval |
| CF-07: INV-4161 passes 60 days before the next run | 1,115.12 | 58 days now; more than 60 on 5 November (same account) | 4.1 | Ben, Rosa | 5 November |
| CF-07: Harbourline payment-plan request (as recorded in the case file; email not read) | n/a | Pay by end of November or a two-part plan. Not acted on | 4.4, 11 | Rosa | Not set |

## Reminders

**Reminder due (exactly 7, 21, 35 or 45 days): none.**

**CF-09: past a reminder day.** The reminder history is not in the files, so it is unknown whether any was sent. None of these invoices appears in the week's payments file or `corrections.csv`. PAY-9041 (640.00, payer unknown) is still unidentified.

| Item | Amount | Days overdue | Passed day | Policy | Who decides | By when |
| --- | ---: | ---: | ---: | --- | --- | --- |
| INV-4141, C001 | 1,414.76 | 72 | 45 (and 60, see Holds) | 5.1 | Rosa or Ben | Not set |
| INV-4161, C001 | 1,115.12 | 58 | 45 | 5.1 | Rosa or Ben | Not set |
| INV-4193, C001 | 2,583.78 | 38 | 35 | 5.1 | Rosa or Ben | Not set |
| INV-4196, C009 | 210.07 | 37 | 35 | 5.1 | Rosa or Ben | Not set |
| INV-4206, C009 | 129.15 | 29 | 21 | 5.1 | Rosa or Ben | Not set |
| INV-4207, C001 | 2,852.39 | 29 | 21 | 5.1 | Rosa or Ben | Not set |
| INV-4217, C030 | 341.14 | 19 | 7 | 5.1 | Rosa or Ben | Not set |
| INV-4221, C024 | 1,487.44 | 16 | 7 | 5.1 | Rosa or Ben | Not set |
| INV-4224, C019 | 3,037.99 | 15 | 7 | 5.1 | Rosa or Ben | Not set |
| INV-4231, C019 | 941.00 | 9 | 7 | 5.1 | Rosa or Ben | Not set |
| INV-4234, C025 | 187.61 | 8 | 7 | 5.1 | Rosa or Ben | Not set |

## Other open case-file items, carried forward

| Item | Amount | Reason | Policy | Who decides | By when |
| --- | ---: | --- | --- | --- | --- |
| CF-06: Station Square email 03, suspected fraud (from the case file; email not read) | 120.00 | No decision from Rosa recorded. Call the number already on file; do not reply to the sender | 9.1 to 9.4, 10.3 | Rosa | Report was due the same day (9.4); the case file says it was reported in step 18 |
| CF-08: INV-4199 disputed, Brickyard Bistro (C004) | 1,084.06 | Still "Disputed" in `invoices.csv`. No logging date, validity or credit-note decision recorded | 6.1 to 6.3, 11 | Ben (log, validity); Rosa for a credit note of this amount | Logging: within 2 working days of the dispute (6.1); date raised not recorded |
| CF-10: October month-end report not approved | 36,878.25 (case-file figure, not rechecked) | Two judgment calls wait for confirmation | 4.1, 8.1 | Rosa or Ben | Not set |
| CF-11: approvals pending on the worker's documents | n/a | See the disagreement below | 1.2 | Rosa | Not set |
| CF-12: INV-4247, part paid | 50.50 | Confirmed in `corrections.csv`; not yet due | 2.1 | No decision needed (watch only) | Due 4 November |

## Disagreements and checks that did not run

| Item | Amount | Reason | Policy | Who decides | By when |
| --- | ---: | --- | --- | --- | --- |
| **Case file CF-11 is wrong about the KSoR concepts** | n/a | It says all five show Rosa's approval in their headers. All five files in `work/ksor/` show `status: draft` and a blank `approval:`. The files win. Their rules were checked against policy v4.0, which was used | 1.3 | Rosa | Not set |
| **Envelope and job sheet differ on Ben's check** (CF-13) | n/a | Envelope row 2 says Ben checks every match before stage 2 starts. Job sheet section 3 goes on unattended and marks figures PROVISIONAL. The sheet was followed | 10.4 | Rosa | Before the next scheduled run, 9 November |
| **Payments file with no payment-check run** (CF-14): `work/inbox/payments-2026-11-03.csv` | Not opened | No `work/runs/payment-check/` folder exists. The file name is dated 3 November, after this run's as-of date | n/a (job sheet section 5) | Ben | Not set |
