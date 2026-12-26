# HFC Master POS – PWA update

Standalone Progressive Web App for Herbal Food Corner. Deploy this repository as a separate Netlify site; do not replace the existing HFC website.

## Deploy
- GitHub repository: `HerbalFoodCorner/HFC-Master-POS`
- Branch: `main`
- Build command: leave blank
- Publish directory: `.`

## Current release features
- Offline-capable PWA shell and IndexedDB local storage.
- Persistent local login across refresh; explicit Log out clears the local session.
- Product add/edit/delete; products with sales history are archived to preserve bill references.
- Admin-editable SKU prefix and next sequence; product form auto-fills SKU and allows a manual unique override.
- Ingredient and cost-item register for ingredients, gas, water, electricity, labour, packaging and other costs.
- Purchase/stock quantities and weighted-average unit cost tracking at opening balance; ingredient usage is costed at saved WAC in production batches.
- Production batches record output, itemised ingredient/utility costs, cost per output unit and leftover quantity/decision.
- Admin can change display device name and device code; internal device UUID remains stable.
- Admin password change with show/hide toggle; backup restore PIN and JSON backup.
- Audit records for important changes.

## First login
Username: `admin`
Password: `1234`
Change the password immediately in Settings.

## Important limitations
This is a local-device PWA release, not yet a production-certified multi-device system. Data does not automatically sync between phones. The current password storage is a local prototype implementation and is not suitable for internet-exposed multi-user authentication. A backend with server-side authentication, conflict-safe sync, full recipe/yield costing, cash management, credit/customer ledger, printer integration, and comprehensive reports is still required before live business use. Always test with sample data and maintain backups.
