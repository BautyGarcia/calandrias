# Las Calandrias

Booking website and back office for Las Calandrias, a cabin complex in Tandil, Argentina. Guests check availability and pay online; the owners manage reservations, cabins and site content from an admin panel.

Live: https://calandrias.com.ar

![Las Calandrias home page](docs/screenshot.jpg)

## Features

- Per-cabin availability calendar and online booking with Mercado Pago Checkout Pro. The price is recalculated on the server from the cabin's base nightly rate, weekday discount and monthly overrides, and availability is checked again before the payment is created.
- Mercado Pago webhook with signature validation that creates the reservation after payment and sends a confirmation email (Resend + React Email).
- Two-way Airbnb calendar sync: each cabin exposes an iCal feed for Airbnb to import, and a daily Vercel cron (plus a "sync now" button in the admin) imports Airbnb bookings from their iCal URLs.
- Double bookings blocked at the database level with a PostgreSQL exclusion constraint on overlapping date ranges per cabin.
- Admin panel on a separate subdomain (host-based rewrite in `middleware.ts`): reservations (confirm, cancel, manual bookings and blocked dates), cabin editor with pricing and images, site texts, FAQs, reviews, gallery, contact details and a switch to turn online bookings on or off.
- Admin access limited to an email allowlist, with password reset by email.
- SEO: dynamic sitemap, robots.txt, editable metadata and structured data.

## Tech stack

- Next.js 15 (App Router), React 19, TypeScript
- PostgreSQL with Drizzle ORM
- better-auth for admin authentication
- S3-compatible object storage for uploaded images
- Mercado Pago, Resend, node-ical
- Tailwind CSS 4, shadcn/ui, React Hook Form, Zod
- Vitest

## Getting started

Requires Node 22 (`.nvmrc`) and pnpm.

```bash
pnpm install
cp .env.example .env.local   # then fill in the values
pnpm db:push                 # apply lib/schema.ts to the database
pnpm dev
```

Environment variables (see `.env.example`):

- Database: `DATABASE_URL`, `DATABASE_URL_SESSION` (used only by drizzle-kit)
- Auth: `BETTER_AUTH_SECRET`, `BETTER_AUTH_URL`, `ADMIN_EMAILS`
- Storage: `S3_ENDPOINT`, `S3_REGION`, `S3_BUCKET`, `S3_ACCESS_KEY_ID`, `S3_SECRET_ACCESS_KEY`, `S3_PUBLIC_BASE_URL`
- Payments: `MP_ACCESS_TOKEN`, `MP_WEBHOOK_SECRET`
- Email: `RESEND_API_KEY`, `RESEND_FROM_EMAIL`
- Cron: `CRON_SECRET`
- Site: `NEXT_PUBLIC_SITE_URL`, `NEXT_PUBLIC_ADMIN_URL`, `NEXT_PUBLIC_GA_TRACKING_ID`, `NEXT_PUBLIC_GTM_ID`

Drizzle does not model the overlap exclusion constraint, the `updated_at` triggers or the reorder function. Their SQL is in `supabase/migrations/`.

Other scripts: `pnpm test` (Vitest), `pnpm lint`, `pnpm build`, `pnpm email:dev` (email template preview).

## Project structure

```
app/            public pages, admin panel (app/admin) and API routes (app/api)
components/     UI, booking calendar and admin components
emails/         React Email templates
lib/            database schema and queries, auth, payments, Airbnb sync
utils/          pricing, calendar and iCal helpers
tests/          Vitest suites
```
