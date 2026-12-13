Review notes — Stage 1
Before generating
Implicit condition: AC-1 says the page lists "the user's orders" — it assumes the user is logged in and that only their orders appear. A literal conversion checks that orders are listed, not that another user's orders are absent.
Undefined value: AC-3 says the filter "offers all statuses", but the card never lists the statuses. Any concrete status in a step is a guess → flag as AMBIGUOUS.
Boundary: AC-2 — the interesting tests are at 10 vs 11 orders (page 2 with exactly one order). AC-4 is a second boundary: "inclusive" lives at the first and last day of the range.
Defects found
Draft line	Criterion	What I changed
All steps — header and the four fields written on one line	Format (convention)	Rewrote every step in the fixed template: "Test Step N" header, then Source AC, Precondition, Action, Expected Result, each on its own line.
Steps 1, 3, 4, 7, 12, 13 — "User is logged in", "at least 1 order", "at least 2 orders"	Precise	Named test users A–F with concrete order numbers, dates, statuses and totals.
Step 2 — dates without year, no order numbers or totals	Precise	Added full dates, order numbers and totals; expected rows listed in order.
Step 3 — "No pagination controls are shown (assumption)"	Precise / open point	Removed the guess; flagged [⚠ AMBIGUOUS] — card doesn't say what happens at exactly 10.
Step 7 — "every order status defined in the system… needs confirming"	Testable	No expected list = can't pass/fail. Flagged [⚠ AMBIGUOUS], statuses to come from PO.
Step 8 — "Repeat this step for each status"	Precise (one action per step)	Split into Step 8 (Delivered) and Step 9 (Cancelled).
Step 9 — "list does not change until Apply is clicked (assumption)"	Traceable	Behaviour before "Apply" is not in AC-3 — invented step. Removed; raised as a question for PO.
Steps 10–11 — "D1 to D5"	Precise	Replaced with real dates 01.06.2026–05.06.2026; time-zone question flagged [⚠ AMBIGUOUS].
Steps 10–11 — date range entered with no format defined	Precise / open point	The card does not define the date format or input method for the range; flagged [⚠ AMBIGUOUS] in both steps (DD.MM.YYYY assumed).
Step 12 — "second order in the list"	Precise / open point	Click "View details" on a named order (#100302). The card does not define what the details page shows, so date, status and total are flagged [⚠ AMBIGUOUS] instead of stated as fact.
Complete — checked	Complete	6 ACs; every AC has ≥1 step (AC-1: 1–2, AC-2: 3–6, AC-3: 7–9, AC-4: 10–11, AC-5: 12, AC-6: 13–14). Counted.
Merged ACs — checked	Traceable	Every step has exactly one Source AC; no step mixes two ACs. Checked line by line.
Control pass
Step 2 · Traceable (merged ACs) · AC-2 and AC-3 in one step with several independently failing outcomes (confirmation message, link works, single use, expiry after an hour).
Step 2 (also Steps 3, 4) · Precise · "User has a registered account" / "a valid reset link" — no test data: no email, no passwords, no link timing.
Step 5 · Traceable (invented step) · Source AC: — — unregistered-email behaviour is sensible but not in any AC; must be raised on the ticket, not kept as a step.
Hardest call
AC-4: a literal conversion tests a range in the middle of the data and drops the "inclusive" edges — an order placed exactly on the first or last day of the range (including late on the last day, and in which time zone) is never checked.

Second pass
