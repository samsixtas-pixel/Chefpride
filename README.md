# Chef's Pride Restaurant Website

Responsive static restaurant site for Chef's Pride in Dar es Salaam. The website includes the restaurant menu, cart, WhatsApp order handoff, location and contact details.

## Deploy

This is a static site with no build step or server runtime. Upload the contents of this directory to any static host (Netlify, Cloudflare Pages, GitHub Pages, or a web host). Keep `index.html`, `css/`, `js/`, and `assets/` together.

For local preview, run `python3 -m http.server 8000` from this directory and open `http://localhost:8000`. Opening the HTML file directly also works, but an HTTP server is closer to the hosted environment.

`_headers` contains Netlify-compatible security and cache headers. Other hosts can use the equivalent settings in their control panel.

## Before publishing

- Confirm the WhatsApp number `255698741459` in `index.html` and `js/app.js`. It must be the restaurant's active number in international format.
- Confirm the address, opening hours, email address and all menu prices. These are currently site content and are not fed from an authoritative back office.
- Replace any unavailable social links with verified business profiles.
- Confirm the restaurant has rights to use all supplied photos. Photos are bundled locally under `assets/images/`; several dead source URLs from the previous version were replaced with available food photos.

## What this site does

- Displays menu categories, item descriptions and prices in TZS.
- Keeps a cart in browser memory while the current page is open.
- Builds an order message and opens WhatsApp for the customer to send it.
- Uses local image files so menu and hero photography do not depend on Unsplash at runtime. Google Fonts remain an optional external request; system fallbacks are defined in CSS.

## Operational limits

This is a static marketing and ordering front end, not a restaurant management system. It has no server-side order persistence, payment processing, customer accounts, inventory control, admin menu editor, delivery tracking, or order monitoring. Orders are only received if the customer completes the WhatsApp handoff.

## Structure

```text
index.html
css/style.css
js/app.js
assets/images/
_headers
README.md
```
