# Boba Bar POS

A milk tea shop point-of-sale system with a Java backend and an HTML/CSS/JS
front end, employee accounts, product availability controls, checkout, and
date-filterable sales reports.

## Run it

No build tool or external dependencies are required; run with a recent JDK:

```
cd milktea-pos
java Server.java
```

After the server starts, it opens **http://localhost:8080** in the default
browser when desktop browsing is supported. Otherwise, open the URL manually.
The POS always opens at a single PIN entry screen; employee names are shown only after verification. Demo accounts are:

| PIN  | Employee username | Role |
|------|-------------------|------|
| 1234 | Eloiza            | Employee |
| 2345 | Mara              | Employee |
| 3456 | Kistine           | Employee |
| 9999 | Alex (Manager)     | Admin |

These are demo credentials. To use a different port, run `java Server.java 9090`.

Multiple browsers and terminals can use the server simultaneously. Employee
accounts and product availability are managed by admins. Admins can also view
sales reports; the backend enforces these permissions independently of the UI.
Unavailable products are clearly labelled, cannot be added to an order, and
are rejected by the checkout API if availability changes while ordering.

## Database and persistence

The original system had no database: employees and the menu were hardcoded,
and transactions were stored in `sales_log.csv`. It now uses
`pos_database.json` as a local, file-backed JSON document database for employee
accounts, product availability, and sales. Passwords are stored as salted
PBKDF2 hashes. Database updates are written to a temporary file and replace
the database file atomically where the filesystem supports it.

On first startup, existing sales in `sales_log.csv` are imported into the JSON
database. New sales are stored in the database and appended to the CSV for
compatibility. The report reads the JSON database. Back up
`pos_database.json` to preserve the system data across restarts. This is a
single-server local database file, not a shared multi-host database service.
The existing menu catalog (prices, sizes, sugar/ice choices and add-ons)
remains defined in `Server.java`.

## API overview

- `POST /api/login` — `{ pin }` (the employee's PIN or assigned password).
- `GET /api/session` — validates the current bearer token and returns the
  employee username, name, and role to the current authenticated page.
- `POST /api/logout` — invalidates the current bearer session.
- `GET /api/menu` — drinks, current availability, sizes, sugar/ice levels and
  add-ons.
- `PATCH /api/menu` — admin-only product availability update.
- `GET`, `POST`, `PUT`, `PATCH /api/employees` — Manager-only account management.
- `POST /api/checkout` — validates the order and payment server-side, then
  saves the sale. Requires `Authorization: Bearer <token>`.
- `GET /api/report?range=today|week|all` — admin-only summary; `week` is a
  rolling seven-day window.
- `GET /api/report?range=custom&from=YYYY-MM-DD&to=YYYY-MM-DD` — admin-only
  summary for the inclusive date range.
- `GET /api/monthly-report?year=YYYY&month=1-12` — Manager-only January-to-December
  revenue, transaction, and product totals calculated from recorded POS sales,
  with a comparison to the prior month.

Every page load starts at the PIN screen. After a PIN is verified, the server
keeps a bearer session in memory for requests from that page. The browser does
not save or restore the token, so refreshing or reopening the POS requires a
PIN again. Manual logout invalidates the active server session. Date filters
use the browser's calendar date picker.
