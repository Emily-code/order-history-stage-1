TECH-342 — Order history: test steps

Test data used below:

User A: anna.orders@techshop.test — 3 orders: #100301 (05.01.2026, Delivered, £45.00), #100302 (10.02.2026, Cancelled, £120.50), #100303 (15.03.2026, Delivered, £19.99)
User B: boris.orders@techshop.test — 2 orders: #200101, #200102
User C: chris.ten@techshop.test — exactly 10 orders, #300001–#300010 (one per day, 01.04.2026–10.04.2026)
User D: dana.eleven@techshop.test — exactly 11 orders, #400001–#400011 (one per day, 01.05.2026–11.05.2026; #400011 is the newest)
User E: eva.dates@techshop.test — 5 orders, one per day: #500001 (01.06.2026) … #500005 (05.06.2026)
User F: felix.empty@techshop.test — no orders

Statuses "Delivered" and "Cancelled" are placeholders. [⚠ AMBIGUOUS: the card never lists the order statuses — full list needed from PO]

Test Step 1
  Source AC:        AC-1
  Precondition:     User A is logged in and on the account page.
  Action:           Click "Order history".
  Expected Result:  The order-history page opens (page heading "Order history" is shown).

Test Step 2
  Source AC:        AC-1
  Precondition:     User A is logged in and on the order-history page. User B's orders #200101 and #200102 exist.
  Action:           Read the order list.
  Expected Result:  Exactly 3 rows, in this order: #100303 (15.03.2026, Delivered, £19.99), #100302 (10.02.2026, Cancelled, £120.50), #100301 (05.01.2026, Delivered, £45.00). Orders #200101 and #200102 are not listed. [⚠ AMBIGUOUS: the card does not define how dates are displayed in the list; dates above are written as DD.MM.YYYY for readability only — display format needed from PO]

Test Step 3
  Source AC:        AC-2
  Precondition:     User C (exactly 10 orders) is logged in.
  Action:           Open the order-history page.
  Expected Result:  All 10 orders #300010–#300001 are shown on one page. [⚠ AMBIGUOUS: card does not say whether pagination controls are hidden at exactly 10 orders]

Test Step 4
  Source AC:        AC-2
  Precondition:     User D (exactly 11 orders) is logged in.
  Action:           Open the order-history page.
  Expected Result:  Page 1 shows 10 orders, #400011 down to #400002. Pagination controls are visible.

Test Step 5
  Source AC:        AC-2
  Precondition:     User D is on page 1 of the order-history page.
  Action:           Click the "Next page" pagination control.
  Expected Result:  Page 2 shows exactly 1 order, #400001. No page-1 order is repeated.

Test Step 6
  Source AC:        AC-2
  Precondition:     User D is on page 2 of the order-history page.
  Action:           Click the "Previous page" pagination control.
  Expected Result:  Page 1 shows #400011 down to #400002 again, in the same order.

Test Step 7
  Source AC:        AC-3
  Precondition:     User A is logged in and on the order-history page.
  Action:           Open the status filter drop-down.
  Expected Result:  Every order status is offered once. [⚠ AMBIGUOUS: "all statuses" is never defined — expected list must come from PO before this step can pass or fail]

Test Step 8
  Source AC:        AC-3
  Precondition:     User A is logged in and on the order-history page.
  Action:           Select "Delivered" in the status filter and click "Apply".
  Expected Result:  Exactly 2 rows are shown: #100303 and #100301. #100302 (Cancelled) is not shown.

Test Step 9
  Source AC:        AC-3
  Precondition:     User A is logged in and on the order-history page.
  Action:           Select "Cancelled" in the status filter and click "Apply".
  Expected Result:  Exactly 1 row is shown: #100302. #100301 and #100303 are not shown.

Test Step 10
  Source AC:        AC-4
  Precondition:     User E is logged in and on the order-history page.
  Action:           Enter the date range 02.06.2026 – 04.06.2026 and click "Apply". [⚠ AMBIGUOUS: the card does not define the date format or input method for the range (typed field or date picker) — DD.MM.YYYY is assumed here]
  Expected Result:  Exactly 3 rows are shown: #500004, #500003, #500002. #500001 and #500005 are not shown.

Test Step 11
  Source AC:        AC-4
  Precondition:     User E is logged in and on the order-history page.
  Action:           Enter the date range 03.06.2026 – 03.06.2026 and click "Apply". [⚠ AMBIGUOUS: the card does not define the date format or input method for the range (typed field or date picker) — DD.MM.YYYY is assumed here]
  Expected Result:  Exactly 1 row is shown: #500003. [⚠ AMBIGUOUS: card does not say whose time zone defines the order date at the range edges]

Test Step 12
  Source AC:        AC-5
  Precondition:     User A is logged in and on the order-history page.
  Action:           Click "View details" on order #100302.
  Expected Result:  The details page of order #100302 opens. [⚠ AMBIGUOUS: the card does not define the contents of the order details page — whether it shows the date 10.02.2026, status Cancelled and total £120.50 must be confirmed with PO]

Test Step 13
  Source AC:        AC-6
  Precondition:     User F (no orders) is logged in.
  Action:           Open the order-history page.
  Expected Result:  An empty-state message is shown with a link to the catalogue. No order rows are shown. [⚠ AMBIGUOUS: exact empty-state text not given on the card]

Test Step 14
  Source AC:        AC-6
  Precondition:     User F is on the order-history page with the empty state visible.
  Action:           Click the catalogue link in the empty-state message.
  Expected Result:  The catalogue page opens.
