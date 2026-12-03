# eQ Care V2

eQ Care, designed in the eQ Commerce style (orbit layout, top navigation, colours, fonts, background, components and animations). All content is eQ Care's own.

## How to open

Open any `.html` file straight in the browser. Nothing to install, no server and no build step. `index.html` is the Dashboard and the top navigation links every other page. An internet connection is needed only for the fonts (Inter and Manrope from Google Fonts).

## Demo, not the live app

- This is a clickable prototype. There is no backend: saving, sending, syncing and deleting show the right confirm, toast or refusal message, but nothing is stored, and a reload starts the page fresh. The only thing kept in the browser is which notifications you have read.
- All people, companies, emails, phone numbers, IPs and plates are test placeholders (for example `qa.admin@example.test`), not real customer data.
- Still to be confirmed with the real app:
  - Reports: the Washes by source figures (52 / 38 / 21 / 0) are made up.
  - Settings: the plan (Premium Multi-site), the Fortnox demo company "Walkthrough QA AB" (org 556000-1112), the test admin emails and the Bays tab content.
  - Dashboard: last-year values and data outside the last 30 days.

## Demo logins

| Where | What |
|---|---|
| Console | PIN `123456` unlocks the wash-bay tablet |

## Not yet

- Grid view: pages open in the Orbit view; the grid toggle (top right) switches to the grid. Each grid page has a List / Grid switch and status tiles. Reports and Settings show an overview of every report or section in grid mode.
- Top bar: the eQ Orbit chip replaces Wheel. Search is a square icon button that opens a full search view (pages, quick actions, and the current page's own search); Ctrl+K or / also opens it.
- No real sign-in, roles or backend.

## Files

- `*.html` – one self-contained file per page (styles, scripts, data and icons inline).
- `src/` – the design components the Dashboard is built from (`Dashboard.html`, `Topbar.html`).

## Design

- Fonts: Inter (body) and Manrope (headings and big figures).
- Ground `#0F1518`, surfaces `#141B1F` and `#1C262C`, text `#F1F5F7`, muted text `#A9B3B8`, lines `#4A565C` and `#3A454B`.
- Accents: mint `#8FE6C3`, cyan `#6FD8EC`, gold `#F2C94C`, orange `#F0834E`, red `#FFA8A8`, violet `#C89BFF`.
- Shared parts on every page: top bar with the 4 tabs, orbit with nodes and a reading panel, primary and ghost buttons, tags, switches, eQ dropdowns and date picker, drawers, confirm dialogs and toasts.

## Figma

All pages are on the "eQ Care-V02" page of the eQ Product Figma file: https://www.figma.com/design/98UGxddGaNRP4kukRdMeCh/?node-id=22-8393

- Sections 01–11: screenshots of every page and its states.
- Editable main frames and a Components section: in progress (Dashboard and Settings done).

## Navigation

| Tab | Pages |
|---|---|
| Overview | Dashboard, Console, My jobs |
| Management | Bookings, Customers, Services, Invoices |
| Analytics | Reports, Audit log, Email log |
| Workspace | Settings |

## Status colours (locked, same as eQ Care V1)

Done `#8fe6c3` · Washing `#f0834e` · Waiting `#f2c94c` · Late `#c89bff` · Booked `#a9b3b8` · Overdue/error `#ffa8a8`

Logo: orange tile `#FF9900` with the black eQ mark.

## Pages

| Page | File | Built from (eQ Commerce layout) |
|---|---|---|
| Dashboard | `index.html` | Orbit overview |
| Console | `console.html` | Wash-bay tablet, matches the original app: PIN unlock and lock, today's queue and next 14 days (orbit and cards), start / resume / review missed / start early, stopwatch with pause, add-on time, damage, cancel with reason, wash complete. Demo PIN 123456 |
| My jobs | `myjobs.html` | Matches the original app: When, Plate, Service, Status table with sort, empty state, example week, orbit view |
| Bookings | `bookings.html` | Matches the original app: status counts, Date and Payer filters, original columns, New booking in 3 steps (Company, Direct pay, Own fleet), booking details with confirms |
| Customers | `customers.html` | Matches the original app: Companies and Direct pay tabs, bulk Change billing cycle, Import, Add company / Add customer, company page with 9 tabs (Vehicles, Pricing, Services, Users, Notifications, Settings), all refusal messages, orbit view |
| Services | `services.html` | Matches the original app: Services, Add-ons and Recipes tabs, Add service (number, kind, base price, duration, foreign prices EUR/DKK/NOK, Public/Private visibility), add-ons with adjustable time, recipes in ml, deactivate instead of delete when used by bookings, orbit view |
| Invoices | `invoices.html` | Matches the original app: status tabs and Sync filter, bulk Mark ready in batches, Generate invoices (period, preview, one draft per company), invoice drawer with lines, totals, exchange rate and credit notes, actions per status (Draft/Ready/Sent/Paid/Void), credit note (whole or chosen lines), all refusal messages, orbit view |
| Reports | `reports.html` | Matches the original app: 7d/30d/90d/YTD range, KPI tiles with change vs prior period, Revenue (SEK and EUR over time, booking mix, outstanding), Washes (per day, by source), Services (top services, breakdown, product usage), Customers (top 10, breakdown), Operators (PIN-unlocked washes), Export CSV per report, orbit view |
| Audit log | `auditlog.html` | Matches the original app: every change newest first, entity nodes, action and person filters, Load more, entry details with before/after, console actions show the operator, immutable (no edit or delete), orbit view |
| Email log | `emaillog.html` | Matches the original app: last 7 days summary (sent, failed, skipped, waiting), status nodes, type filter, Load more, details per email with attempts, provider id, error or the reason it was skipped, orbit view |
| Settings | `settings.html` | Matches the original app: General (branding, defaults, contact, invoice details), booking address and embed widget, wash sites with opening hours, blocked periods and bays, team and console PINs, reviews, notification switches, Fortnox connection, subscription plans, orbit view |

## Dashboard data

The Dashboard uses the figures from the developed app (30 days): Revenue 166 331 kr (−6 % vs prior 30d), 45 €, 117 completed washes (+4 %), 56 active customers, 57 fleet vehicles, 0 % bay utilization, water not measured, plus the same queue, upcoming bookings and recent invoices (QA test data). Last-year values and data outside the last 30 days are placeholders.

## Changelog

| Date | Change |
|---|---|
| 2 Dec 2026 | Dashboard in the eQ Commerce orbit style, top navigation, Console, My jobs, Bookings; Orbit view only (grid toggle disabled) |
| 3 Dec 2026 | Customers, Services, Invoices, Reports, Audit log, Email log, Settings; eQ-styled dropdowns and date picker |
| 3 Dec 2026 | Grid view turned on for every page: cards, status tiles and List / Grid switch; Reports and Settings overviews |
| 3 Dec 2026 | Top bar: eQ Orbit chip replaces Wheel; icon-only search opens a full search view |
