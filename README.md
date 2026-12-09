# KISAN TECH Full-Stack Starter

**Brand:** KISAN TECH  
**Tagline:** Smart Farming, Better Future.  
**Local focus:** Kishtwar / Chenab Valley, Jammu & Kashmir

This is a runnable Next.js + PostgreSQL + Prisma starter project with a database-backed storefront, seeded sample products, product API, service-request API, and basic admin metrics page.

## Included
- Responsive customer storefront
- Agriculture, horticulture, tools and stationery categories
- Product catalog read from PostgreSQL
- Prisma schema for users, products, categories, orders, order items, schemes, service requests and coupons
- Seed data for sample products/categories
- `GET/POST /api/products`
- `POST /api/services`
- Basic admin metrics at `/admin`

## Requirements
- Node.js 20+
- PostgreSQL database
- npm

## Run locally
1. Extract the ZIP and open the project folder.
2. Install dependencies: `npm install`
3. Copy `.env.example` to `.env` and set a real PostgreSQL `DATABASE_URL`.
4. Generate Prisma client: `npm run prisma:generate`
5. Create database tables: `npx prisma migrate dev --name init`
6. Seed sample catalog: `npm run prisma:seed`
7. Start: `npm run dev`
8. Open `http://localhost:3000`

## Before production launch
This is a foundation project, not yet a secure, fully launchable commerce system. Do not publish `/admin` until admin authentication and role checks are added. Add and test:
- Customer/admin authentication, password hashing or OTP provider, session management and authorization
- Complete product/category CRUD admin screens
- Checkout, stock reservation, order creation and order status updates
- Payment gateway server-side verification (e.g. Razorpay), webhook validation and refunds
- SMS/email/WhatsApp providers and notification templates
- Shipping/delivery rules, returns, GST/invoice requirements and business policies
- Image upload/storage provider, file validation and product gallery
- Security headers, rate limiting, logging, backups, monitoring and privacy policy
- Official scheme content verification and admin review workflow
- Tests, accessibility, performance and deployment secrets configuration

## Important sample-data note
Prices and product details are illustrative seed data. Confirm product labels, legal requirements, availability and real prices before selling. Never display unverified pesticide, fertilizer or government scheme claims.


## Business Contact Details (provided by owner)
- Mobile: 9103513981
- WhatsApp: 9103513981
- Delivery orders: Contact 9103513981

The storefront now displays these contact details and provides click-to-call and WhatsApp contact links. Other social, department, supplier, and external links can be added after the app is created.
