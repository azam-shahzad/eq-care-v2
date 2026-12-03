# eQ Care V2

eQ Care, designed in the eQ Commerce style (orbit layout, top navigation, colours, fonts, background, components and animations). All content is eQ Care's own.

- `index.html` – the page you open in the browser (self-contained).
- `src/` – the design components the page is built from (Dashboard, Top bar).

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
