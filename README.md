# FruVera website starter

A responsive candy-store storefront with interactive category browsing, search, product filters, a local-storage cart, language selector (English/Telugu/Hindi hero copy), location field, newsletter interaction, and preview login/checkout modals.

## Run locally

Open `index.html` in a modern browser. No build step or package install is required.

## Important: preview vs production

This is a front-end starter/demo, not yet the complete production e-commerce system described in the FruVera specification. The cart is stored in the browser only. OTP, customer accounts, PostgreSQL persistence, Razorpay payments, shipment creation/tracking, admin authorization, real product inventory and email/newsletter delivery are **not connected**. The UI deliberately tells customers that checkout is preview-only rather than pretending a payment or order succeeded.

## Production integration plan

Recommended production architecture:
- React + TypeScript + Tailwind + i18next frontend
- Node.js/Express REST API
- PostgreSQL + Prisma
- SMS OTP provider (MSG91 or 2Factor), server-side sessions, rate limits and OTP expiry
- Razorpay Orders API and server-side signature verification; never trust client payment success
- Shiprocket/Delhivery adapter with PIN serviceability, rates, shipment creation and verified webhooks
- Cloudinary/object storage for product images
- Separate admin authentication and role-based access

Before launch, configure actual merchant/provider accounts and secrets in server environment variables. Enter verified product, ingredient, allergen, nutrition, manufacturer, FSSAI and batch/expiry information; do not publish placeholder food claims.

## Suggested next build phases
1. Convert this storefront to React + TypeScript components.
2. Add Prisma schema and migrations for users, OTP verifications, addresses, categories, products, variants, inventory, carts, orders, payments, shipments, coupons, support tickets and admin roles.
3. Implement OTP/session endpoints and protected customer profile/address routes.
4. Implement server-priced cart, Razorpay order creation/verification and idempotent payment webhooks.
5. Implement shipping-provider adapter, serviceability/rate lookup, shipment creation and signed tracking webhooks.
6. Build secure admin dashboard for catalog, stock, orders, refunds, shipments, customers and settings.
7. Add automated tests for payment failures, duplicate callbacks, out-of-stock orders and unserviceable PIN codes.

## Sample catalogue

The displayed product names, prices, ratings and imagery are illustrative demo content only. Replace with your real product data and approved images before taking orders.
