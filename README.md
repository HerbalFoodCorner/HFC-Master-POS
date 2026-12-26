# HFC Master POS — PWA starter release

This is a standalone installable Progressive Web App for Herbal Food Corner. It does not connect to the existing HFC website or its database.

## Included in this release
- Installable PWA shell and service-worker caching
- Local IndexedDB storage on each device
- Demo Admin sign-in (`admin` / `1234`)
- Product catalogue and stock quantity field
- Basic sales billing with channel, discount, cash/credit/partial payment and due
- Purchase log, production batch log and leftover decision field
- Basic sales/channel report and audit log
- JSON export and PIN-protected backup import
- Device ID displayed in the app

## Important limitations — not yet production-ready
This is a working local prototype, not the complete business system described in the HFC Master requirements. Do not use it as the only record system for real transactions yet.

Not implemented: secure password hashing and full role/permission management; automatic two-phone synchronisation; robust merge/conflict resolution; weighted-average ingredient costing; recipe and yield costing; Kanda batch blending and full leftover stock treatment; supplier consignment/payables; customer accounts/collections; cash drawer reconciliation; expenses/drawings and separate bank/personal ledgers; commission history; printable 80mm multilingual receipts; full inventory movements/expiry/wastage; advanced profit reports; immutable audit protections; and comprehensive restore validation/rollback.

The demo PIN is visible in this README and must be replaced by a production authentication system before business use. Backup PIN is a basic local gate, not enterprise-grade security. PWA data belongs to the browser profile on that device; clearing browser data can erase it. Backups are essential. Two phones do not share data automatically.

## Deploy to Netlify from GitHub
1. Upload all files and folders in this ZIP to the root of `https://github.com/HerbalFoodCorner/HFC-Master-POS` on the `main` branch.
2. In Netlify choose **Add new site → Import an existing project → GitHub** and select `HerbalFoodCorner/HFC-Master-POS`.
3. Build command: leave blank. Publish directory: `.`
4. Deploy. Open the generated `https://....netlify.app` URL in Android Chrome.
5. Chrome menu → **Install app** or **Add to Home screen**.

The existing HFC website is not modified by these steps. Netlify deployment and GitHub upload require the user's own account authorisation.
