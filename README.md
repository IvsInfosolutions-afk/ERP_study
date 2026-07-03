# ERP_study

Multi-tenant ERP/POS platform for shops — Laravel backend, Flutter frontend.

## Roles
- **Super Admin** — manages shops, subscription plans, suspends/activates accounts
- **Admin** — shop owner; manages employees, products, pricing, discounts
- **Employee** — POS billing, barcode scan/search, raises price-mismatch issues

## Stack
- Backend: Laravel, Sanctum, Filament
- Frontend: Flutter, Riverpod, local SQLite sync (offline-first)
