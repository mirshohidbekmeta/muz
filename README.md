# FROSTORA — Refrigerator Store

Professional responsive storefront built with HTML5, CSS3 and Vanilla JavaScript.

## Run
Open `index.html` directly in a modern browser. No build tools, npm packages or Live Server are required. For hosting, upload the complete folder to Netlify or Vercel.

## Included
- 35 refrigerator / freezer product images from the supplied archive.
- One central JavaScript product catalogue with unique product IDs.
- Search, category filters, price filter and sorting.
- Product details, single-original-image gallery and lightbox.
- Favorites, cart quantities, checkout form and local order history.
- Dark / light theme, Uzbek / Russian / English selector and responsive mobile navigation.
- Demo profile, newsletter feedback, empty states, accessible labels and keyboard-close modals.

## Data and persistence
The product catalogue is in `app.js` in the `PRODUCTS` array. Cart, favorites, orders, theme, language and demo profile are stored in browser `localStorage`.

## Important demo limitations
This is a frontend-only demo store. Orders are saved in the current browser only. No payment gateway, server database, email provider, real customer account, or Telegram bot is connected. Do not collect real customer data until a secure backend is connected. Newsletter subscription only confirms a demo action.

## Images
Original user-supplied images are kept in `assets/products/`. Each product references one unique image. Since the archive provides one original image per product, no unrelated images are fabricated for the product gallery.
