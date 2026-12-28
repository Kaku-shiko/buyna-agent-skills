# Merchant dashboard and storefront acceptance

Apply to product merchants with these capabilities. Preserve unrelated releases, stable tenant boundaries and the approved storefront design.

## Navigation and payment

- Derive Orders and Paid (已支付 / 支払済み) from the same merchant-scoped order state. Count orders once. Include paid orders in Orders, filter Paid before pagination and order by payment time. Never show implemented modules as disabled when counts are zero. Do not label a paid order as a paying customer.
- Refresh counts and lists together on entry, foreground return, confirmed changes and a bounded visible-page interval. Read local committed data. Avoid repeated provider queries on passive refresh. Preserve open details, local edits and keyboard focus. Expired sessions must stop exposing private data.
- Only trusted server verification can settle orders. Test pending, invalid signatures, amount/currency mismatch, duplicate callbacks, paid and cancelled fixtures. Verify that refresh cannot double-settle, release inventory twice or mark redirects paid.
- In merchant payment settings show the actual collection switch, currency and unique configured methods as recognizable brand marks or generic card icons. Give each a localized accessible name and tooltip. Derive methods from device capabilities without exposing callback URLs, secrets, internal verification placeholders or duplicate device lists. Keep device-specific checkout eligibility and operator diagnostics separate. Enabling collection does not prove settlement.

## Product and category editing

- Use existing icon components for familiar actions. Use a filled star for the primary image, arrows for ordering, X for detaching and trash for permanent deletion. Disable boundary moves. Provide translated title and accessible name, keyboard focus, usable touch targets and confirmation before irreversible actions. Keep essential fields, error messages and business labels readable.
- After upload, reorder, save and reload, verify image order and first image in storefront and editor. Test detaching separately from tenant-scoped permanent deletion. Respect storage quotas, foreign references and shared-media protections.
- Edit localized category labels by stable ID, scoped project and seller. Validate names, escape output and reject stale revisions. Preserve existing associations, URLs, ordering and image ownership. Propagate to dashboards, backups, filters, editors, breadcrumbs, headers, homepage, footer, drawer, search and catalog in each supported language.
- Verify desktop and narrow touch layouts, a second session or fresh connection, and old category links. Use isolated fixtures for writes. Check deployed bytes and cache behavior for all seller routes. Never publish unrelated design previews. State separately which checks used fixtures, live reads and authorized live writes.
