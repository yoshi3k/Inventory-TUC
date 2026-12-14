# TUC Inventory Control

Mobile-first inventory app for The Upper Cabinet Ltd. Single-file `index.html`, Supabase backend.

- **Data:** Supabase schema `inv` (tables are not exposed to the API). The app only calls member-checked
  `public.inv_*` functions; writes are atomic, logged in `inv.movements`, and protected against double
  submission by an idempotency key.
- **Login:** Supabase Auth email/password. Users must also be listed in `inv.members`.
- **Key in this file:** publishable key only. It cannot read or change inventory without a member login.
- **Deep link (for future QR labels):** `?l=LOC-0042` opens that location.

Phase 1 (Dec 2026): count mode, seals, fastener and edgebanding calculators, review queue.
Next: year-end snapshot lock and accountant XLSX export.
