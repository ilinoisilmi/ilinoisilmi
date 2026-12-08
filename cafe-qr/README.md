# Common Cup — public Table 1 QR demo

**Public preview:** https://ilinoisilmi.github.io/ilinoisilmi/?table=1

This is a phone-first, single-table café menu and ordering demonstration. It is published from the `ilinoisilmi/ilinoisilmi` public GitHub repository using GitHub Pages.

## Demo staff access

- Open **Staff access** in the footer.
- Enter demo code: `2468`.
- The dashboard contains Overview, Orders, Sign-ups and Table QR sections.

The code is intentionally a client-side demonstration gate, not real security. Anyone with browser developer tools can inspect the public files and bypass it. Do not use it to protect real customer information.

## What works in the public preview

- Mobile-first public menu, search and category filters.
- Table 1 is selected from the `?table=1` QR destination.
- Shopping bag and demo order confirmation.
- Demo sign-up form.
- Staff dashboard with local order and sign-up views, filters and CSV downloads.
- Downloadable Table 1 QR that points to the published public page.

## Important limitations

This is a static front-end preview. Orders, sign-ups and cart data are stored in the current browser's local storage only. They do **not** reach café staff, sync to another phone, or persist in a shared online database. The sign-up form displays a notice not to enter real contact details. No payment, kitchen ticket, email/SMS, or receipt service is connected.

Before a café uses this with actual customers, add a real backend/database and server-side staff authentication, then test order submission, staff notifications, data access and privacy/consent flows. A static hosting URL and QR do not provide those backend services.

## Local development

Run `python -m http.server 8000` from this folder and open `http://localhost:8000/?table=1`. The source files are `index.html`, `styles.css` and `app.js`; the `site/index.html` output is a self-contained build with the live QR embedded.