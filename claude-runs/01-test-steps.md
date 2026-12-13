## Prompt
Convert these acceptance criteria into test steps using this template.

📋 TECH-342 — Order history

Description:
Registered users can see a list of their past orders, filter it by status and by
date range, and open any order to view its details. The list is paginated, 10
orders per page, newest first.

Acceptance criteria:
AC-1  On the account page, clicking "Order history" navigates the user to the
      order-history page, which lists the user's orders newest first with order
      number, date, status and total for each.
AC-2  The list shows 10 orders per page; when the user has more than 10 orders,
      pagination controls appear and the user can move between pages.
AC-3  Selecting a status in the status filter and clicking "Apply" shows only
      orders with that status; the status filter offers all statuses.
AC-4  Entering a date range and clicking "Apply" shows only orders placed within
      that range, inclusive.
AC-5  Clicking "View details" on an order opens that order's details page.
AC-6  A user with no orders sees an empty-state message with a link to the
      catalogue.

Out of scope:
- Guest (not logged-in) users
- Downloading invoices
- Reordering from history

Template:
Test Step [number]
  Source AC:        [AC tag(s) this step covers]
  Precondition:     [System state / user state required before action]
  Action:           [Precise user or system action]
  Expected Result:  [Observable, verifiable outcome]

  ## Response

  Here are 14 test steps covering AC-1 to AC-6. Nothing out of scope is included (no guest users, invoices or reorder). A few gaps in the ACs are listed at the end. I filled those gaps with assumptions marked (assumption).

Test Step 1
Source AC: AC-1
Precondition: User A is logged in, has at least 1 order and is on the account page.
Action: Click "Order history".
Expected Result: The order-history page opens.

Test Step 2
Source AC: AC-1
Precondition: User A is logged in with 3 orders placed on different dates (e.g. 05.01, 10.02, 15.03). User B has 2 orders of their own.
Action: Open the order-history page.
Expected Result: Only User A's 3 orders are listed, with none of User B's. They are sorted newest first (15.03, 10.02, 05.01). Each row shows an order number, date, status and total that match the order records.

Test Step 3
Source AC: AC-2
Precondition: User is logged in with exactly 10 orders.
Action: Open the order-history page.
Expected Result: All 10 orders appear on one page. No pagination controls are shown (assumption).

Test Step 4
Source AC: AC-2
Precondition: User is logged in with exactly 11 orders.
Action: Open the order-history page.
Expected Result: Page 1 shows the 10 newest orders. Pagination controls are visible.

Test Step 5
Source AC: AC-2
Precondition: Same as Step 4, with the user on page 1.
Action: Use the pagination controls to go to page 2.
Expected Result: Page 2 shows exactly 1 order, the oldest one. None of the page-1 orders are repeated.

Test Step 6
Source AC: AC-2
Precondition: User is on page 2 (from Step 5).
Action: Use the pagination controls to go back to page 1.
Expected Result: Page 1 shows the same 10 newest orders as in Step 4, in the same order.

Test Step 7
Source AC: AC-3
Precondition: User is logged in and on the order-history page.
Action: Open the status filter.
Expected Result: The filter offers every order status defined in the system, with no status missing or duplicated. The full list of statuses needs confirming.

Test Step 8
Source AC: AC-3
Precondition: User has orders in at least 2 different statuses (e.g. 2 "Delivered" and 1 "Cancelled").
Action: Select "Delivered" in the status filter and click "Apply".
Expected Result: Only the 2 "Delivered" orders are listed. Repeat this step for each status the user has orders in.

Test Step 9
Source AC: AC-3
Precondition: Same as Step 8.
Action: Select "Delivered" in the status filter without clicking "Apply".
Expected Result: The list does not change until "Apply" is clicked (assumption, based on the AC's wording).

Test Step 10
Source AC: AC-4
Precondition: User has orders placed on 5 consecutive days, D1 to D5.
Action: Enter a date range from D2 to D4 and click "Apply".
Expected Result: Only the D2, D3 and D4 orders are shown, so both boundary dates are included. The D1 and D5 orders are not shown.

Test Step 11
Source AC: AC-4
Precondition: Same as Step 10.
Action: Enter a date range from D3 to D3 and click "Apply".
Expected Result: Only the D3 order is shown.

Test Step 12
Source AC: AC-5
Precondition: User has at least 2 orders and is on the order-history page.
Action: Click "View details" on the second order in the list.
Expected Result: The details page for that order opens. Its order number, date, status and total match the row that was clicked.

Test Step 13
Source AC: AC-6
Precondition: User is logged in and has no orders.
Action: Open the order-history page.
Expected Result: An empty-state message is shown with a link to the catalogue. No order list or pagination controls are shown.

Test Step 14
Source AC: AC-6
Precondition: Same as Step 13, with the empty state visible.
Action: Click the catalogue link.
Expected Result: The catalogue page opens.

Gaps to clarify with the PO or analyst

Statuses: the ACs don't list the order statuses, which Step 7 needs.
10 or fewer orders: the ACs don't say whether pagination controls are hidden in this case. Step 3 assumes they are.
Empty filter result: it's unspecified what appears when a status or date filter matches no orders, and whether that uses the AC-6 empty state.
Combined filters: it's unspecified whether status and date filters can be combined, and whether filters stay applied when moving between pages.
Invalid date range: the expected behaviour isn't defined for a start date after the end date, or for only one date entered.
Time zones: for the inclusive boundaries, it's unclear whether the order date uses the user's local time or server time.
Same-date orders: there's no tie-break order defined for orders placed on the same date.
